# T1 Delegated call chain

## Description

One login, then one exchange per hop, up to the node. This is the central question: can the chain carry a user's identity, with tokens that are only good for the next service? The first exchange against LS Login happens here.

**Runs against:** both. On the mock, it only shows that the commands work, as `aud` and `client_id` come from our `mock/oidc.json`.

## Expectations

1. Login gives `typ: at+jwt`, `aud` with the client's ID (our own observation, 2026-10-20), a `sub` that is the same for the same account (the LS Login team, 2026-11-03; compared in [T4](t4-lifetime.md#expired-token)), and a refresh token, as `offline_access` is requested.
2. After each exchange, `sub` hasn't changed, and `aud` holds the next hop's ID and, according to the LS Login team (2026-11-19, [A19](../testbed/assumptions.md#assumptions)), the exchanging client's ID as well. If `aud` holds only the next hop's ID, record that as a difference.
3. A call through the gateway gives 200: the gateway sees its ID in `aud`, the node sees its own, with the same `sub` and `traceparent`, hop limit 8 then 7, and `act: null`. Without the group, the node answers 403, or 502 with `refused: userinfo` if user info gives no answer. The rows are still valid, and [T3](t3-groups.md) goes into why.
4. Through the orchestrator, too: 200 (or as above) over three services, with `aud` changing at each.
5. A token with only a URL in `aud` is accepted by the gateway, but LS Login refuses its next exchange, which the gateway reports as 502. This follows from the `aud` rule ([A3](../testbed/assumptions.md#assumptions)).
6. Exchanged tokens pass the same checks as in FOCA.

For the public client, no outcome is expected.

## Steps

### Provider and clients

```text
tb> clients
tb> discovery
```

Provider `lslogin`, `ls_login_rules_emulated: false`, four or five clients (five with the public client), and token exchange among the grant types. Note which of `entitlements` and `eduperson_entitlement` are in `scopes_supported` and `claims_supported`: the node reads both claims ([T3](t3-groups.md)). No testbed rule applies from here on: refusals are LS Login's own, with `refused_by: provider`.

### Login: user to client

```text
tb> login user --as client
```

The session shows a URL. Copy it into a browser, as a container can't open one, and log in with **account A**. It returns to `http://localhost:18994/callback`, which Compose forwards to the session. At the consent page, note what it lists, including whether it mentions offline access or how long the service may act ([Delegated access](../testbed/delegated-access.md#consent-once-explicitly)), and don't deselect entitlements.

### Hop 1: client to gateway

```text
tb> exchange to-gw --as client --from user --audience @gateway
```

`@gateway` stands for the gateway's client ID. If that's refused, try the same with `--resource`:

```text
tb> exchange to-gw --as client --from user --resource @gateway
```

If only `--resource` works, set `TESTBED_TARGET_PARAM=resource` in `lslogin.env` and [restart the services](../setup/configuration.md#changing-settings-during-a-session).

**If the registration app or the exchange refuses a bare client ID, stop and raise it:** see the first question below.

The URL form of the same hop:

```text
tb> exchange to-gw-url --as client --from user --resource @gateway.url
tb> call gateway --token to-gw-url
```

### Hop 2: gateway to node

```text
tb> call gateway --token to-gw --save direct --traceparent 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

The gateway validates the token, exchanges it for the node, and forwards the request. The result has one row per service. This is also the first real check that exchanged tokens pass FOCA's checks.

### Hop 2: which form names the node

The gateway's own exchange names the node as `TESTBED_TARGET_PARAM` says, by default its bare client ID (`audience`). If the gateway's registration only lists the node's URL form, hop 2 fails with `refused: exchange`. Either way, try each form as the gateway:

```text
tb> exchange t1-node-id --as gateway --from to-gw --audience @node
tb> exchange t1-node-res --as gateway --from to-gw --resource @node
tb> exchange t1-node-url --as gateway --from to-gw --resource @node.url
tb> exchange t1-node-both --as gateway --from to-gw --audience @node --resource @node.url
tb> show t1-node-id
tb> call node --token t1-node-id
```

Use `show` and `call node` on one that worked, in place of `t1-node-id`. Then set `TESTBED_TARGET_PARAM` for T2-T5 in `lslogin.env`, and [restart the services](../setup/configuration.md#changing-settings-during-a-session): `audience` if the ID works in `audience`, `resource` if it only works in `resource`, `resource-url` if only the URL form does, `both` if only both together do. With `resource-url`, the gateway also gets a token with only its URL in `aud` in the orchestrator variant below, which it can't exchange again (expectation 5): a 502 there is then expected.

### Variant: client to orchestrator, orchestrator to gateway

```text
tb> exchange to-orch --as client --from user --audience @orchestrator
tb> call orchestrator --token to-orch --save chained
```

### Variant: public client to gateway

The mock can't answer this, as it refuses it outright. Without a public client (`TESTBED_PUBLIC_CLIENT_ID` empty), skip it, and record "not registered".

```text
tb> login pub --as public
tb> exchange pub-gw --as public --from pub --audience @gateway
```

## Questions it answers

### Are bare client IDs accepted as resource indicators?

Or how else does the next hop's ID get into `aud`?

- **Yes:** FOCA's outgoing exchange names targets by client ID, and the token flow of [proTES #391](https://github.com/elixir-cloud-aai/proTES/issues/391) stands.
- **No:** the `aud` rule and URL indicators clash, and chains can't work ([C3](../testbed/assumptions.md#constraints)). This blocks #391's token flow until one of them changes. proTES 0.5.0's architecture stays the fallback.

**Answered (2026-12-04): yes.** Bare client IDs were added as resource indicators by the LS Login operators ([A14](../testbed/assumptions.md#assumptions)) and are accepted in both `audience` and `resource`, placing the target's client ID (alongside the exchanging client's ID) into `aud`. Note that LS Login requires `requested_token_type=urn:ietf:params:oauth:token-type:access_token` on exchange requests (`400 invalid_request` without it).

### Can a token with only a URL in `aud` be exchanged again?

We expect not, since the exchanging client's ID must be in `aud`.

- **No:** tokens for a service that forwards must carry its client ID. URL forms only work for the last hop.
- **Yes:** the `aud` rule is looser than described, and either form works. Then we need to know how LS Login maps a URL to a client.

**Answered (2026-12-04): yes.** Contrary to expectation 5, `gateway` exchanged `to-gw-url` (whose `aud` held `[<client ID>, "https://tx-test-gateway.elixir-on.cloud/"]`, without `<gateway ID>`) for `node`, and the call completed with `200`. How LS Login maps the URL resource indicator back to the exchanging client remains to be confirmed with the LS Login team.

### Which parameter names the target: `audience`, `resource` or both?

The LS Login team says that both are validated (2026-11-03). The outcome decides the default of FOCA's outgoing exchange, and what ends up in `aud` for each.

**Answered (2026-12-04): both work, individually or together.** Passing a bare client ID in `audience` or `resource` produces the same `aud` (`[<exchanging client ID>, <target ID>]`); passing a URL in `resource` puts the URL in `aud`; passing both puts all three values in `aud`. `TESTBED_TARGET_PARAM=audience` is kept for T2–T5.

### What's in `client_id` after an exchange?

- **The exchanging client:** nodes can allow-list their callers with FOCA's `security.auth.clients`. As `sub` is the user, FOCA treats them as user tokens, which is right.
- **The original client:** nodes can't see even the last hop. That goes into #391's "Identity and tracing".

**Answered (2026-12-04): the exchanging client.** At each hop, `client_id` in the exchanged token is set to the client that called the exchange (`<client ID>` at `orchestrator`/`gateway`, `<orchestrator ID>` at `gateway` in the chained run, and `<gateway ID>` at `node`).

### Do exchanged tokens have the same `typ`, `alg` and keys as login tokens?

- **Yes:** nothing changes.
- **No:** FOCA's settings `token_types` and `algorithms` have to allow them, on every node. That would go into the operator docs, or get fixed on LS Login's side.

**Answered for `typ`: no; for `alg` and keys: yes (2026-12-04).** Exchanged tokens carry `typ: JWT`, not `at+jwt`, and so do login tokens of LS Login's new proxy (seen in a run on 2026-11-18, [#10](https://github.com/elixir-cloud-aai/token-exchange-flow-testbed/issues/10)). The services refuse them with the reason `type`, so the chain stops at the gateway. To go on, accept `JWT` with `TESTBED_TOKEN_TYPES` ([Token types](../setup/configuration.md#token-types)), and record which tokens carry which type, under `typ` in [What to record](#what-to-record). Both login and exchanged tokens use `alg: RS256` and `kid: rsa1`, and passed FOCA-equivalent validation at every hop once `JWT` was accepted.

**What it changes:** FOCA nodes must set `security.auth.token_types` the same way, to `at+jwt`, `application/at+jwt` and `JWT`. That also lets ID tokens of the same issuer through, so that only `aud` tells them apart. FOCA's default stays as it is; whether LS Login can issue `at+jwt` goes into the proposals for LS Login ([#17](https://github.com/elixir-cloud-aai/token-exchange-flow-testbed/issues/17)).

### Can public clients exchange?

Discovery at `/oidc/` lists the auth method `none`, and at `/cas/oidc` doesn't ([What we've seen](../testbed/assumptions.md#what-weve-seen)). That says nothing about exchange.

- **Yes:** Krini's backend can wait.
- **No:** the backend comes with proTES 0.6.0, as #391 expects. No FOCA change either way.

**Still open (2026-12-04):** no separate public client was registered.

## What to record

| Step | Record | Result |
|---|---|---|
| Provider and clients | Provider, grant types, and which entitlement scopes and claims are listed | Provider `lslogin` (`https://login.aai.lifescience-ri.eu/oidc/`, `ls_login_rules_emulated: false`), 4 confidential clients (no separate public client). `grant_types_supported`: `authorization_code`, `implicit`, `client_credentials`, `refresh_token`, `urn:ietf:params:oauth:grant-type:token-exchange`, `urn:ietf:params:oauth:grant-type:device_code`. Both `entitlements` and `eduperson_entitlement` are listed in `scopes_supported` and `claims_supported`. |
| Login | `sub`, `typ`, `aud`, `client_id`, `exp` minus `iat`, whether there's a refresh token, what the consent page lists, and whether it mentions offline access | `sub`: `<sub of account A>` (`<hex>@lifescience-ri.eu`); `typ`: `at+jwt` (`alg: RS256`, `kid: rsa1`); `aud`: `<client ID>`; `client_id`: `<client ID>`; `exp - iat`: `3600` s (`expires_in: 3599`); refresh token: yes (`typ: JWT`, `aud: <client ID>`, 31 days / `2678400` s). Consent page: _to be filled in_. |
| Hop 1 | Which parameter works, `aud`, `client_id`, `azp`, `exp` minus `iat`, `scope`, `typ` | Both `audience` and `resource` work with bare client IDs, but `requested_token_type=urn:ietf:params:oauth:token-type:access_token` is required (`400 invalid_request` without it). `aud`: `[<client ID>, <gateway ID>]`; `client_id`: `<client ID>`; `azp`: `null`; `exp - iat`: `3600` s (`expires_in: 3599`); `scope`: `entitlements openid offline_access`; `typ`: `JWT` (`alg: RS256`, `kid: rsa1`). Also returned a 31-day refresh token (`aud: <gateway ID>`). |
| URL form | `aud`, the status of the call | `aud`: `[<client ID>, "https://tx-test-gateway.elixir-on.cloud/"]`. `call gateway --token to-gw-url`: **`200`** (`policy: allowed` at `node`; LS Login exchanged `to-gw-url` for `node` despite `<gateway ID>` not being in `aud`, differing from expectation 5). |
| Hop 2 | `client_id` at each hop, `exp` minus `iat` at the node | `call gateway --token to-gw`: **`200`** (`hop_limit`: `8` -> `7`, same `sub` and `traceparent` with `trace_origin: received`, `act: null`). `client_id`: `<client ID>` at `gateway`, `<gateway ID>` at `node`. `exp - iat` at `node`: `3600` s (`expires_in: 3599`). |
| Which form names the node | Which of the four exchanges worked, `aud` of that token, the status of `call node`, and the `TESTBED_TARGET_PARAM` set for T2-T5 | All four worked (`t1-node-id`, `t1-node-res`, `t1-node-url`, `t1-node-both`). `aud` of `t1-node-id`: `[<node ID>, <gateway ID>]` (`t1-node-res`: same; `t1-node-url`: `["https://tx-test-node.elixir-on.cloud/", <gateway ID>]`; `t1-node-both`: `["https://tx-test-node.elixir-on.cloud/", <node ID>, <gateway ID>]`). `call node --token t1-node-id`: **`200`** (`policy: allowed`). `TESTBED_TARGET_PARAM=audience` for T2–T5. |
| Orchestrator | Status, `aud` at each hop | `call orchestrator --token to-orch`: **`200`** (`hop_limit`: `8` -> `7` -> `6`, `act: null` at all hops). `aud`: `[<client ID>, <orchestrator ID>]` at `orchestrator`, `[<orchestrator ID>, <gateway ID>]` at `gateway`, `[<node ID>, <gateway ID>]` at `node`. |
| Public client | Both results, and the error if any; "not registered" without a public client | Not registered. |
| Registration app | What it accepted, and anything that needed approval | Bare client IDs and URL resource indicators were added by the LS Login operators by hand ([A14](../testbed/assumptions.md#assumptions)); group assignments required VO admins. _Add any other approval/UI notes._ |
