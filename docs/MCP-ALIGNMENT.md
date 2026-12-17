# MCP specification alignment

This page maps the changes in each MCP specification revision to what the
Kavrynt runtime does with them. It covers the three most recent revisions,
newest first: `2026-07-28`, `2025-11-25`, and `2025-06-18`.

Kavrynt is a Gateway and an Operator, not an MCP server, an end-user MCP
client application, or an authorization server. That position decides most
rows:

- The **Gateway** proxies MCP Streamable HTTP requests from clients to
  registered MCP servers. It reads at most the first 1 MiB of a POST body and
  parses only the JSON-RPC `method` and `id`, whether the body is an array (a
  batch), and `params.name` of `tools/call`. Everything else in a message is
  forwarded unchanged, unless the opt-in policy filter rewrites a `tools/list`
  answer. Of the request headers it removes only the credential
  headers (`Authorization`, `Cookie`, `Proxy-Authorization`), hop-by-hop
  headers, and method-override headers, plus any header
  `gateway.config.stripRequestHeaders` names ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)).
  When policy filtering applies to `tools/list`, it also removes the client's
  `Accept-Encoding` header, including `identity`, so the filter can read the
  uncompressed answer. Of the response it returns only the MCP headers
  clients need and those `gateway.config.allowResponseHeaders` adds
  ([Gateway behaviour](components/gateway/README.md#behaviour)).
- The **Operator** runs one short MCP client session per `Ready` server to
  list its tools and record its reported identity
  ([Operator tool discovery](components/operator/README.md#tool-discovery)).
- **MCP client authentication** is on by default in the chart
  ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md),
  [SPEC-0014](../specs/0014-client-auth-by-default/spec.md)). The tool
  authorization policy and audit events are opt-in
  ([SPEC-0012](../specs/0012-tool-authorization-policy/spec.md),
  [SPEC-0013](../specs/0013-audit-events/spec.md)).

This page describes `develop` on 2026-12-12 (chart version `1.0.0-beta.5`).
It describes only behavior that an `Implemented` spec, or the component doc
for a shipped part, covers; a Draft spec is not a promise. When a row says a
check applies, it applies with the default
`gateway.config.strictProtocol: true`. With it `false`, a request that fails
the protocol checks is forwarded while clients migrate, except that the
method and tool name character checks still run when a policy is on, and a
policy still refuses a POST body it cannot classify or one whose `Mcp-Method`
or `Mcp-Name` header disagrees with the body.

The protocol version header is checked on every request. The `Mcp-Method` and
`Mcp-Name` cross-checks and the name checks need the parsed body, so a POST
body larger than 1 MiB is forwarded without them, or refused (`400`) when a
policy is on because the policy cannot classify it. A known `Content-Length`
over `gateway.config.maxRequestBytes` (4 MiB by default) gets `413` before
any of the body is read. A body sent without a known length is limited as it
is read, but an earlier check can refuse it first: with policy on, a chunked
5 MiB JSON POST gets `400` after the inspection limit because the policy
cannot classify it, rather than reaching the 4 MiB limit for `413`
([SPEC-0038](../specs/0038-gateway-request-size-limit/spec.md)).

## Status labels

| Status | Meaning |
| --- | --- |
| **Enforced** | Kavrynt implements the required behavior itself, or checks the rule on every applicable request and refuses violations. |
| **Passed through** | Kavrynt forwards the change without enforcing it as a whole. The row names any part Kavrynt does check. |
| **Unsupported** | Kavrynt does not implement the behavior itself. A server-generated response may still pass through; the row names what Kavrynt cannot provide. |
| **Not Kavrynt's role** | The rule binds MCP clients, MCP servers, or authorization servers. Kavrynt does not implement it; the row says what, if anything, Kavrynt checks on its own side. |
| **Not applicable** | Process, governance, or editorial guidance with no protocol behavior for Kavrynt to implement. |

## Protocol versions Kavrynt accepts

The Gateway accepts `MCP-Protocol-Version` values `2024-11-05`,
`2025-03-26`, `2025-06-18`, `2025-11-25`, and `2026-07-28`; another value gets
`400` with the supported list. A request without the header is treated as
`2025-03-26`, and the Gateway does not add the header. From `2026-07-28`, a
`POST` whose body carries a method must also carry `Mcp-Method`
([SPEC-0018](../specs/0018-streamable-http-routing/spec.md),
[`internal/mcpmeta`](../internal/mcpmeta/mcpmeta.go)).

## MCP 2026-07-28

A SEP that changes several behaviors has one row per behavior where Kavrynt
handles the parts differently; each row links the same SEP. An entry with
neither a SEP nor a linked PR is marked as such.

| Change | MCP spec | Kavrynt status | What Kavrynt does |
| --- | --- | --- | --- |
| [SEP-2567](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567): remove protocol-level sessions and `Mcp-Session-Id`; list endpoints no longer vary per connection | Removed | Passed through | The Gateway creates no session of its own and requires none. It forwards `Mcp-Session-Id` for a server that still uses one; with MCP client authentication on it binds the ID to its caller ([SPEC-0042](../specs/0042-caller-bound-sessions/spec.md)), and with `sessionAffinity: MCPSession` it sends the session to the pod that started it ([SPEC-0026](../specs/0026-mcp-session-affinity/spec.md)). A 2026-only server simply gets no session ([issue #199](https://github.com/kavrynt/kavrynt/issues/199)). |
| [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575): make MCP stateless; remove `initialize` and `notifications/initialized`; version, capabilities, and identity travel in `_meta`; version mismatches use `UnsupportedProtocolVersionError` | Removed, Changed | Passed through | The Gateway forwards `initialize` and reads no `_meta`, so it neither requires nor checks the version, capabilities, client info, or server info those fields carry. It validates only the `MCP-Protocol-Version` header against its known versions and answers an unknown version with `400` and the supported list (on a POST, as JSON-RPC `-32600`), not `UnsupportedProtocolVersionError`. The Operator's discovery client still starts with `initialize` and offers `2025-06-18` ([Operator tool discovery](components/operator/README.md#tool-discovery), [issue #198](https://github.com/kavrynt/kavrynt/issues/198)). |
| [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575): add `server/discover` | New | Passed through | The Gateway forwards `server/discover` and counts a `-32601` answer carried by a successful HTTP response as a normal answer, not an error, so that probe does not raise the route's error rate. HTTP errors still count as errors; HTTP `400` with `-32601` is `client_error`. A `POST` that calls it must carry `Mcp-Method` from `2026-07-28` like any other. The Operator does not call it; discovery still begins with `initialize`. A server that speaks only `2026-07-28` and refuses `initialize` is not discovered by Kavrynt, and no test covers that case: the e2e and example servers answer `2025-06-18` ([Operator tool discovery](components/operator/README.md#tool-discovery), [issue #198](https://github.com/kavrynt/kavrynt/issues/198)). |
| [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575): replace the GET stream and `resources/subscribe`/`resources/unsubscribe` with a long-lived `subscriptions/listen` POST-response stream | New, Removed | Passed through | A `subscriptions/listen` POST is forwarded, and its `text/event-stream` response is flushed event by event for as long as the client stays connected ([Gateway behaviour](components/gateway/README.md#behaviour)). The Gateway does not implement subscriptions ([issue #200](https://github.com/kavrynt/kavrynt/issues/200)). It still accepts `GET` and `DELETE`; a 2026 server's `405` to either is passed back and counted as `ok` ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md)). |
| [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575): remove `ping`, `logging/setLevel`, and `notifications/roots/list_changed` | Removed | Passed through | The Gateway has no special handling and does not block these messages. A policy can decide on the POST carrying one ([SPEC-0012](../specs/0012-tool-authorization-policy/spec.md)), and an audit event records its method ([SPEC-0013](../specs/0013-audit-events/spec.md)). |
| [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575): remove SSE stream resumability, event IDs, and `Last-Event-ID` | Removed | Passed through | `Last-Event-ID` is forwarded unchanged ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md)). The Gateway keeps no resumption state and does not redeliver messages; a server that ignores the header, as the revision says, is unaffected. |
| [SEP-2663](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2663): move tasks to the `io.modelcontextprotocol/tasks` extension; `tasks/get` and `tasks/update`, no `tasks/list` | Changed | Passed through | The Gateway does not parse task handles, `tasks/get`, or `tasks/update`; it forwards them inside the body beyond the method and tool name it reads. The Operator does not use tasks for discovery ([SPEC-0044](../specs/0044-strict-forwarding/spec.md), [issue #203](https://github.com/kavrynt/kavrynt/issues/203)). |
| [SEP-2322](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2322): Multi Round-Trip Requests; servers return `InputRequiredResult` with `inputRequests`, clients retry with `inputResponses`; no separate server-to-client requests on a stream | New, Changed | Passed through | The Gateway forwards results and SSE events without inspecting `resultType`, `inputRequests`, or `inputResponses`. A retry is a new `tools/call` POST and is decided again by the policy ([SPEC-0012](../specs/0012-tool-authorization-policy/spec.md)); the policy never sees the server's embedded requests as separate calls. |
| [SEP-2322](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2322): every result carries `resultType` (`complete` or `input_required`) | New | Passed through | The Gateway neither requires nor adds `resultType`; it forwards the result. The Operator's discovery reads `initialize`'s `protocolVersion`, `capabilities.tools`, and `serverInfo`, and each `tools/list` entry's `name`, `description`, `inputSchema`, and `annotations`; it never reads `resultType`, so an older server that omits the field still works ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| [SEP-2243](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2243): require `Mcp-Method` and `Mcp-Name` on Streamable HTTP POSTs | New | Passed through | The Gateway requires `Mcp-Method` from `2026-07-28` and cross-checks it against the body on every POST whose body it reads as a JSON-RPC request (up to 1 MiB), and cross-checks `Mcp-Name` against `params.name` for `tools/call`. A mismatch gets `400` with JSON-RPC `-32600`. A larger body is not checked (see the note above). It does not require `Mcp-Name` for `tools/call`, does not check `Mcp-Name` for `resources/read` or `prompts/get`, and does not read the body of a GET or DELETE ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md), [SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [SEP-2243](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2243): `x-mcp-header` tool parameters and Base64 sentinel header values | New | Passed through | `Mcp-Param-*` headers pass through unchanged. The Gateway does not read tool schemas for `x-mcp-header`, does not decode `=?base64?...?=` values, and does not compare encoded values with the body ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [SEP-2549](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2549) and [PR #2855](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2855): `ttlMs` and `cacheScope` on the results of `server/discover`, `tools/list`, `prompts/list`, `resources/list`, `resources/read`, and `resources/templates/list` | New | Passed through | The Gateway keeps no result cache and forwards both fields. A policy-filtered `tools/list` answer keeps every field other than the removed tools when the filter finishes; a fail-closed answer carries only `tools` ([SPEC-0016](../specs/0016-policy-filtered-tools-list/spec.md), [issue #201](https://github.com/kavrynt/kavrynt/issues/201)). |
| [SEP-2164](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2164): resource-not-found error code `-32002` changed to `-32602` (changelog minor change) | Changed | Not Kavrynt's role | The MCP server chooses the error code. The Gateway passes the response through unchanged; only a `tools/list` answer is rewritten by the opt-in policy filter ([Gateway behaviour](components/gateway/README.md#behaviour)). |
| [SEP-2468](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2468): authorization servers should send `iss`; clients must validate it | Changed | Not Kavrynt's role | The MCP client application validates `iss` on the authorization response. Kavrynt is the resource server for MCP traffic, and it requires an access token's `iss` to equal a configured issuer ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). The console's own OpenID Connect sign-in is a separate login, not an MCP client. |
| [SEP-837](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/837): clients specify `application_type` during Dynamic Client Registration | Changed | Not Kavrynt's role | Client registration is between the MCP client and the authorization server, and explicitly out of scope for the Gateway ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [SEP-2352](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2352): client credentials are bound to the issuer that issued them | Guidance | Not Kavrynt's role | This is a client duty. Kavrynt does not manage a caller's authorization-server credentials; the Gateway validates tokens from configured issuers ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [SEP-2106](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2106): allow any JSON Schema 2020-12 keywords; add `$ref` and composition bounds; `structuredContent` may be any JSON value | Changed | Passed through | The Gateway forwards schemas and results unchanged. The Operator records a tool's `inputSchema` only when it is a JSON object of at most 16 KiB without control characters, and does not validate keywords or resolve `$ref`; it does not record `outputSchema` or `structuredContent` ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| Remove the `notifications/elicitation/complete` notification and the `elicitationId` field (changelog minor change, no SEP or PR cited) | Removed | Passed through | The Gateway has no elicitation handling; it forwards the messages it receives and does not validate the removed field ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| Error-code allocation policy; `HeaderMismatch` becomes `-32020`, `MissingRequiredClientCapability` `-32021`, `UnsupportedProtocolVersion` `-32022` (changelog minor change, no SEP or PR cited) | Changed | Unsupported | The Gateway does not emit these codes. A header mismatch gets `400` with JSON-RPC `-32600`, not `-32020`; a policy denial uses `-32001`, in the implementation-defined range ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md), [SPEC-0036](../specs/0036-readable-policy-denials/spec.md)). Server-emitted codes pass through unchanged. |
| [SEP-2577](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2577): deprecate Roots, Sampling, and Logging | Deprecated | Passed through | The Gateway has no feature-specific handling and does not block them. A policy can decide on the POST carrying the method ([SPEC-0012](../specs/0012-tool-authorization-policy/spec.md)); the Operator does not use these features. |
| [SEP-2596](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2596): reclassify the HTTP+SSE transport as Deprecated | Deprecated | Unsupported | The Gateway proxies MCP Streamable HTTP only. It does not translate the legacy HTTP+SSE transport, and a `stdio` server is not proxied either ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md)). |
| [SEP-2596](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2596): reclassify `includeContext` values `thisServer` and `allServers` as Deprecated | Deprecated | Passed through | Sampling messages travel on a response stream the Gateway copies without inspecting their fields ([Gateway behaviour](components/gateway/README.md#behaviour), [issue #205](https://github.com/kavrynt/kavrynt/issues/205)). The Gateway does not validate `includeContext`. |
| [PR #2858](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2858): deprecate OAuth 2.0 Dynamic Client Registration in favor of Client ID Metadata Documents | Deprecated | Not Kavrynt's role | Client registration is between the MCP client and the authorization server ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [PR #2710](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2710): schema minimum, maximum, and default are numbers, not only integers | Changed | Passed through | The Gateway forwards `tools/list` unchanged. The Operator stores the input schema as canonical JSON without interpreting its numeric keywords ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| [SEP-2596](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2596): feature lifecycle and deprecation policy, with a deprecated-feature registry | Guidance | Not applicable | This is a specification-process change with no runtime behavior. The shipped behavior is in the [Gateway](components/gateway/README.md) and [Operator](components/operator/README.md) docs; Kavrynt's own change process is in [the spec process](../specs/README.md). |
| [SEP-1850](https://github.com/modelcontextprotocol/specification/pull/1850): formalize the PR-based SEP workflow | Guidance | Not applicable | This is a specification-process change with no runtime behavior. The shipped behavior is in the [Gateway](components/gateway/README.md) and [Operator](components/operator/README.md) docs; see also [the spec process](../specs/README.md). |
| Add `extensions` to `ClientCapabilities` and `ServerCapabilities` (changelog minor change, no SEP or PR cited) | New | Passed through | The Gateway does not read capabilities. The Operator's discovery client sends empty capabilities and reads only `capabilities.tools` ([Operator tool discovery](components/operator/README.md#tool-discovery), [issue #203](https://github.com/kavrynt/kavrynt/issues/203)). |
| [SEP-414](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/414): OpenTelemetry trace context in `_meta` (`traceparent`, `tracestate`, `baggage`) | Guidance | Passed through | The Gateway reads no `_meta` and adds no trace headers. Its audit event carries its own `request_id`, not a trace context ([SPEC-0013](../specs/0013-audit-events/spec.md)). |
| Servers should return `tools/list` in a deterministic order (changelog minor change, no SEP or PR cited) | Guidance | Not Kavrynt's role | The MCP server chooses the order. The Gateway preserves it; policy-filtered answers keep the order of the tools that remain ([SPEC-0016](../specs/0016-policy-filtered-tools-list/spec.md)). |

## MCP 2025-11-25

| Change | MCP spec | Kavrynt status | What Kavrynt does |
| --- | --- | --- | --- |
| [PR #797](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/797): authorization server discovery through OpenID Connect Discovery | Changed | Enforced | The Gateway discovers an issuer's keys from its configured `jwksURI`, or from RFC 8414 metadata, then OpenID Connect metadata, and requires the metadata's `issuer` to match ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [SEP-973](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/973): icons for tools, resources, resource templates, and prompts | New | Passed through | The Gateway forwards `tools/list` unchanged. The Operator records only a tool's name, description, input schema, and behavior hints, so icons never reach `status.tools` or the console ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| [SEP-835](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/835): incremental scope consent through `WWW-Authenticate` | New | Not Kavrynt's role | This is an authorization-server and client flow. The Gateway's own `401` and `403` answers carry the required `scope` and a `resource_metadata` URL ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [SEP-986](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1603): guidance on tool names | Guidance | Passed through | Kavrynt does not validate the specification's naming guidance as such. It applies its own 1-to-128-byte `[A-Za-z0-9_./-]` rule to JSON-RPC methods and `tools/call` names at the Gateway ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)), and to the tool names it records in discovery ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| [SEP-1330](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1330): `ElicitResult` and `EnumSchema` use a standards-based shape for titled and multi-select enums | Changed | Passed through | The Gateway does not parse elicitation results or schemas; it forwards them ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [SEP-1036](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/887): URL mode elicitation | New | Passed through | The Gateway forwards the messages and does not act on the URL ([Gateway behaviour](components/gateway/README.md#behaviour), [issue #205](https://github.com/kavrynt/kavrynt/issues/205)). |
| [SEP-1577](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1577): tool calling in sampling through `tools` and `toolChoice` | New | Passed through | Sampling messages are copied through the response stream without inspection ([Gateway behaviour](components/gateway/README.md#behaviour), [issue #205](https://github.com/kavrynt/kavrynt/issues/205)). |
| [SEP-991](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/991) and [PR #1296](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1296): OAuth Client ID Metadata Documents | New | Not Kavrynt's role | Client registration is between the MCP client and the authorization server, and explicitly out of scope for the Gateway ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [SEP-1686](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1686): experimental tasks with polling and deferred results | New | Passed through | The Gateway forwards task-related methods and fields without tracking tasks; the Operator does not use them for discovery ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [PR #670](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/670): a stdio server may use stderr for all logging, not only errors | Changed | Unsupported | Kavrynt does not proxy `stdio` servers. Run one behind a Streamable HTTP bridge and register the bridge's `http` endpoint ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md)). |
| Add an optional `description` to `Implementation` (changelog minor change, no SEP or PR cited) | New | Passed through | The Gateway forwards the `initialize` result. The Operator records only `serverInfo.name` and `serverInfo.version`, so a description is not kept in status ([SPEC-0004](../specs/0004-reported-server-version/spec.md)). |
| [PR #1439](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1439): a server answers `403` for an invalid `Origin` | Changed | Enforced | The Gateway rejects a request whose `Origin` is neither loopback nor listed in `gateway.config.allowedOrigins` with `403`, before routing or authenticating it ([Gateway behaviour](components/gateway/README.md#behaviour)). |
| Updated security best practices guidance (changelog minor change, no SEP or PR cited) | Guidance | Not applicable | This is guidance, not a protocol change. Kavrynt's concrete protections are specified in [SPEC-0006](../specs/0006-mcp-client-authentication/spec.md), [SPEC-0007](../specs/0007-gateway-bypass-protection/spec.md), and [SPEC-0044](../specs/0044-strict-forwarding/spec.md). |
| [SEP-1303](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1303): return input validation errors as tool execution errors, not protocol errors | Changed | Not Kavrynt's role | The MCP server chooses the error shape. The Gateway records a result with `result.isError: true` as the `tool_error` outcome ([Gateway behaviour](components/gateway/README.md#behaviour)). |
| [SEP-1699](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1699) and [Issue #1847](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1847): polling SSE streams, resumption through GET, and server-initiated closure | Changed | Passed through | The Gateway flushes event streams as they arrive, forwards `Last-Event-ID`, and keeps no resumption state of its own ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md), [Gateway behaviour](components/gateway/README.md#behaviour)). |
| [SEP-985](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/985): align Protected Resource Metadata discovery with RFC 9728; `WWW-Authenticate` optional with a `.well-known` fallback | Changed | Enforced | With MCP client authentication on, the Gateway serves RFC 9728 metadata for each route at `/.well-known/oauth-protected-resource/mcp/<route>` and points `401` answers at it; an unknown route gets `404` ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [SEP-1034](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1034): default values in all primitive elicitation schema types | New | Passed through | The Gateway forwards elicitation schemas without validation ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [SEP-1613](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1613): JSON Schema 2020-12 as the default dialect | Guidance | Passed through | The Operator keeps an input schema as JSON without checking its dialect or keywords; the Gateway forwards it ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| [SEP-1319](https://github.com/modelcontextprotocol/specification/issues/1319) and [PR #1284](https://github.com/modelcontextprotocol/specification/pull/1284): decouple request payloads from RPC method definitions into standalone parameter schemas | Changed | Passed through | The Gateway reads only `method`, `id`, batch-ness, and `tools/call` `params.name`; the Operator reads the `tools/list` fields it records. The schema layout is otherwise untouched ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [SEP-932](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/932), [SEP-994](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/994), [SEP-1302](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1302), [SEP-1730](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1730): governance, communication, working groups, and SDK tiers | Guidance | Not applicable | These are specification-governance changes with no runtime behavior. The shipped behavior is in the [Gateway](components/gateway/README.md) and [Operator](components/operator/README.md) docs; Kavrynt's own process is in [the spec process](../specs/README.md). |

## MCP 2025-06-18

| Change | MCP spec | Kavrynt status | What Kavrynt does |
| --- | --- | --- | --- |
| [PR #416](https://github.com/modelcontextprotocol/specification/pull/416): remove JSON-RPC batching | Removed | Enforced | With `strictProtocol: true` (the default), a JSON array body gets `400` when its opening `[` appears in the inspected prefix. This check applies to every accepted protocol version, not only `2025-06-18`. If leading whitespace fills the inspected prefix (1 MiB plus one byte), the batch is not detected and is forwarded with policy off, subject to the request size limit. With `strictProtocol: false`, batches are forwarded unless a policy is on; a policy refuses a body it cannot classify ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md), [SPEC-0012](../specs/0012-tool-authorization-policy/spec.md)). |
| [PR #371](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/371): structured tool output | New | Passed through | The Gateway forwards `outputSchema` and `structuredContent` unchanged. The Operator records a tool's `inputSchema` only, not its output schema ([Operator tool discovery](components/operator/README.md#tool-discovery)). |
| [PR #338](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/338): MCP servers as OAuth resource servers, with Protected Resource Metadata | New | Enforced | With MCP client authentication on, the Gateway is the resource server, serves the route's Protected Resource Metadata, and answers `401` with a `resource_metadata` URL ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md)). |
| [PR #734](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/734): Resource Indicators (RFC 8707) | New | Enforced | A token is accepted only when its `aud` contains the route's resource URI, `<resourceURL>/mcp/<namespace>.<name>`; the opt-in Gateway audience adds a base-URL audience for listed routes ([SPEC-0006](../specs/0006-mcp-client-authentication/spec.md), [SPEC-0031](../specs/0031-gateway-audience/spec.md)). |
| Security considerations and best practices (changelog major change, no SEP or PR cited) | Guidance | Not applicable | This is guidance. Kavrynt's concrete protections are specified in [SPEC-0006](../specs/0006-mcp-client-authentication/spec.md), [SPEC-0007](../specs/0007-gateway-bypass-protection/spec.md), and [SPEC-0044](../specs/0044-strict-forwarding/spec.md). |
| [PR #382](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/382): elicitation | New | Passed through | The Gateway forwards elicitation messages and does not answer them itself ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [PR #603](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/603): resource links in tool results | New | Passed through | Tool results are copied through; the Gateway does not inspect resource links ([Gateway behaviour](components/gateway/README.md#behaviour)). |
| [PR #548](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/548): `MCP-Protocol-Version` on subsequent HTTP requests | New | Passed through | A present header is checked against the supported versions; an unknown one gets `400` with the list. A missing header is treated as `2025-03-26` rather than rejected, is not added to the forwarded request, and from `2026-07-28` the `Mcp-Method` requirement applies ([SPEC-0018](../specs/0018-streamable-http-routing/spec.md)). |
| Change the lifecycle operation from SHOULD to MUST (changelog major change, no SEP or PR cited) | Changed | Not Kavrynt's role | The MCP client and server perform the lifecycle handshake. The Gateway forwards it; the Operator's discovery client sends `initialize` and `notifications/initialized` ([Operator tool discovery](components/operator/README.md#tool-discovery), [SPEC-0004](../specs/0004-reported-server-version/spec.md)). |
| [PR #710](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/710): `_meta` on more interface types | Changed | Passed through | The Gateway reads no `_meta`. The Operator reads `initialize`'s protocol version, tool capability, and `serverInfo`, plus the `tools/list` entries and their cursor; it does not act on other `_meta` ([Operator tool discovery](components/operator/README.md#tool-discovery), [SPEC-0004](../specs/0004-reported-server-version/spec.md)). |
| [PR #598](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/598): `context` on `CompletionRequest` | New | Passed through | The Gateway forwards completion requests without inspecting the field ([SPEC-0044](../specs/0044-strict-forwarding/spec.md)). |
| [PR #663](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/663): `title` for human-friendly display names | New | Passed through | The Gateway forwards `title`. The Operator records only the tool `name`, `description`, `inputSchema`, and the four behavior hints, so `title` is not kept in status ([Operator tool discovery](components/operator/README.md#tool-discovery)). |

## Why there is no SPEC-0040 or SPEC-0041

The spec index goes from SPEC-0039 to SPEC-0042. This page checked the full
repository history across all refs (the clone is not shallow): no commit
creates, deletes, or mentions a `specs/0040-*` or `specs/0041-*` directory, an
index row, or a requirement with either number. The [spec
process](../specs/README.md) says numbers are assigned in order and never
reused. The history does not record why these two numbers were skipped, and
this page does not guess.

## Keeping this page current

Add a new table when the MCP specification publishes a revision, and update a
row when Kavrynt's behavior changes. Before a release tag, the release
runbook asks for this review: [Release
Steps](RELEASE.md#release-steps).

Each row links to the Kavrynt spec or component doc that owns the behavior.
If a row cites a spec, that spec must be `Implemented` in
[the spec index](../specs/README.md). If a behavior is only in a Draft spec,
leave it out of this page until it ships.

## Sources and verification

MCP side, retrieved 2026-12-12:

- [MCP 2026-07-28 changelog](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx)
- [MCP 2025-11-25 changelog](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-11-25/changelog.mdx)
- [MCP 2025-06-18 changelog](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-06-18/changelog.mdx)
- [MCP 2026-07-28 Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)

Kavrynt side, read for this page:

- [`internal/gateway/api/protocol.go`](../internal/gateway/api/protocol.go):
  protocol-version and header checks.
- [`internal/gateway/api/forwarding.go`](../internal/gateway/api/forwarding.go):
  request shape, method-override stripping, name checks, and the response
  header list.
- [`internal/gateway/api/api.go`](../internal/gateway/api/api.go): proxy
  order, authentication, policy, session binding, response streaming, and
  the request size limit.
- [`internal/gateway/api/traffic.go`](../internal/gateway/api/traffic.go):
  what the Gateway parses and the outcome it records.
- [`internal/operator/discovery/discovery.go`](../internal/operator/discovery/discovery.go):
  the Operator's MCP client session and its bounds.
- [`internal/mcpmeta/mcpmeta.go`](../internal/mcpmeta/mcpmeta.go): accepted
  protocol versions and the shared name rule.
- [Gateway component doc](components/gateway/README.md) and [Operator
  component doc](components/operator/README.md).
