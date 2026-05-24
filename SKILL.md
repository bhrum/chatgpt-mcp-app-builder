---
name: chatgpt-mcp-app-builder
description: Build, deploy, debug, and publish ChatGPT Apps SDK / MCP connector applications, especially custom MCP servers that expose read and write tools to ChatGPT or Agent Studio. Use when the user asks to create a ChatGPT app, connector, custom MCP, VPS/control app, OAuth-linked MCP server, Agent Studio app, or to fix missing write operations, authorization, securitySchemes, tool annotations, deployment, testing, or GitHub publishing for a ChatGPT MCP app.
---

# ChatGPT MCP App Builder

## Core Workflow

1. Confirm the target surface: regular ChatGPT app, Agent Studio connector, or both.
2. Inspect current OpenAI Apps SDK docs when behavior could be current or product-specific. Prefer official OpenAI docs and cite them when explaining product behavior.
3. Scaffold or update an MCP server with Streamable HTTP, `tools/list`, `tools/call`, health checks, CORS, and deployment configuration.
4. Define tools as small, purpose-built operations. Split read, additive write, and destructive write actions instead of one oversized command tool when Agent Studio needs selectable permissions.
5. Add correct descriptor metadata before testing in ChatGPT. For details, read `references/apps-sdk-mcp-checklist.md`.
6. Deploy behind HTTPS with a stable URL when possible. Quick tunnels are fine for testing, but publishable or shared apps should use a stable domain/tunnel.
7. Test raw MCP first, then ChatGPT app settings, then Agent Studio. Do not debug the UI until raw `tools/list` is correct.
8. Commit and publish code only after removing secrets, local key paths, tokens, tunnel tokens, `.env`, and command history.

## Tool Descriptor Rules

For every tool, provide:

- `name`, `title`, `description`, `inputSchema`, and when useful `outputSchema`.
- `annotations.readOnlyHint`: `true` only for tools that do not mutate state.
- `annotations.destructiveHint`: `true` for destructive writes; `false` for additive writes.
- `annotations.openWorldHint`: `true` when the tool touches external systems, shells, remote servers, networks, repositories, accounts, or public state.
- Top-level `securitySchemes`.
- Matching `_meta.securitySchemes` mirror for ChatGPT compatibility.

For Agent Studio write operations:

- Do not rely on `_meta.securitySchemes` alone. Make sure `tools/list` returns top-level `securitySchemes`.
- If the write tool requires account linking, expose OAuth discovery and token endpoints and return `WWW-Authenticate` on unauthenticated MCP calls.
- If write operations still do not appear, refresh the app metadata in ChatGPT settings, reconnect/authorize the app, and click the agent editor's update button.

## OAuth Pattern

Use OAuth for custom MCP apps when Agent Studio or end-user account linking must recognize write operations.

Minimum server pieces:

- `/.well-known/oauth-protected-resource`
- `/.well-known/oauth-authorization-server`
- `/oauth/register` when dynamic client registration is needed
- `/oauth/authorize`
- `/oauth/token`
- Bearer token validation for MCP requests
- `WWW-Authenticate` header pointing at protected-resource metadata

Keep test OAuth minimal but honest. Use PKCE for authorization-code flow. For production, replace in-memory tokens with durable storage and real user/account authorization.

## Deployment

For a VPS deployment:

- Keep `.env` and secrets out of rsync/git. Exclude `.env`, `.git`, `node_modules`, keys, history logs, and generated command audit files.
- Run syntax checks locally and remotely.
- Restart the service and verify `systemctl is-active`.
- Test public HTTPS `tools/list`.
- Test one harmless read and one harmless additive write, such as creating a timestamped file in `/tmp`.

For GitHub publishing:

- Use `gh` if available; if not on `PATH`, locate it before falling back.
- Scan for secrets before committing: private keys, bearer tokens, tunnel URLs with embedded secrets, `.env`, SSH key paths, and command history.
- Prefer a focused commit message that names the product behavior being fixed.

## ChatGPT UI Testing

Before changing ChatGPT cloud settings through browser/computer use, confirm with the user at action time when the next click will update permissions, authorize an app, publish a custom MCP, or save agent configuration.

Testing sequence:

1. Raw MCP `tools/list`: verify write tools show `readOnlyHint: false`, correct `destructiveHint`, top-level `securitySchemes`, and `_meta.securitySchemes`.
2. Raw OAuth: verify authorization code exchange returns a Bearer token and the token can call a harmless write tool.
3. ChatGPT app settings: reconnect or refresh app metadata.
4. Agent Studio connector page: check that write operations appear and toggles can be enabled.
5. Agent preview: ask the agent to perform a harmless write and verify the result through raw MCP or SSH.

## Failure Modes

- Write tools visible in global app settings but absent in Agent Studio usually means the raw descriptor, authorization state, app metadata cache, or unpublished custom MCP state is wrong.
- A single arbitrary shell tool may be classified as too risky or not granular enough for expected UI controls. Add a non-destructive write tool such as `write_text_file` to prove write classification.
- Quick tunnel URLs can break or cache stale metadata. Refresh the ChatGPT app after every server descriptor change.
- If reconnect says an OAuth client is missing, rebuild the app connection after adding OAuth discovery and registration endpoints.

## References

Read `references/apps-sdk-mcp-checklist.md` when implementing descriptors, OAuth, raw tests, or Agent Studio debugging.
