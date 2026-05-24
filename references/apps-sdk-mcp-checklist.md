# Apps SDK MCP Checklist

## Descriptor Checklist

Raw `tools/list` should show this shape for each write operation:

```json
{
  "name": "write_text_file",
  "title": "Write text file",
  "description": "Create or append a UTF-8 text file.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "filePath": { "type": "string" },
      "content": { "type": "string" },
      "mode": { "type": "string", "enum": ["create", "append"] }
    },
    "required": ["filePath", "content"]
  },
  "annotations": {
    "readOnlyHint": false,
    "destructiveHint": false,
    "openWorldHint": true
  },
  "securitySchemes": [
    { "type": "oauth2", "scopes": ["vps.write"] }
  ],
  "_meta": {
    "securitySchemes": [
      { "type": "oauth2", "scopes": ["vps.write"] }
    ],
    "openai/toolInvocation/invoking": "Writing text file",
    "openai/toolInvocation/invoked": "Text file write finished"
  }
}
```

Read-only tools may use:

```json
{
  "annotations": { "readOnlyHint": true, "destructiveHint": false },
  "securitySchemes": [{ "type": "noauth" }],
  "_meta": { "securitySchemes": [{ "type": "noauth" }] }
}
```

## OAuth Checklist

Protected resource metadata:

```json
{
  "resource": "https://example.com/mcp",
  "authorization_servers": ["https://example.com"],
  "scopes_supported": ["vps.read", "vps.write"]
}
```

Authorization server metadata:

```json
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth/authorize",
  "token_endpoint": "https://example.com/oauth/token",
  "registration_endpoint": "https://example.com/oauth/register",
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["none"],
  "scopes_supported": ["vps.read", "vps.write"]
}
```

Unauthenticated MCP calls should return a `401` with a `WWW-Authenticate` header such as:

```text
Bearer resource_metadata="https://example.com/.well-known/oauth-protected-resource", scope="vps.write"
```

## Raw Test Commands

List tools:

```bash
curl -sS -X POST "$MCP_URL" \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Check write descriptors with Node:

```bash
curl -sS -X POST "$MCP_URL" \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' |
node -e '
let s="";
process.stdin.on("data", d => s += d);
process.stdin.on("end", () => {
  const body = JSON.parse(s);
  for (const t of body.result.tools) {
    console.log(`${t.name} readOnly=${t.annotations?.readOnlyHint} destructive=${t.annotations?.destructiveHint} security=${JSON.stringify(t.securitySchemes)}`);
  }
});
'
```

Harmless write test:

```bash
curl -sS -X POST "$MCP_URL" \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"write_text_file","arguments":{"filePath":"/tmp/chatgpt-mcp-test.txt","content":"ok\n","mode":"create"}}}'
```

## Agent Studio Debugging

If write operations do not appear:

1. Confirm raw `tools/list` has top-level `securitySchemes`, not only `_meta.securitySchemes`.
2. Confirm write tools have `annotations.readOnlyHint: false`.
3. Confirm the app is connected or OAuth-linked with the scope used by write tools.
4. Refresh metadata in ChatGPT app settings.
5. Click the agent editor's update button after connector changes.
6. If a banner says the custom MCP must be published for end-user accounts, publish only after replacing quick tunnels and secrets with production-safe config.

## Safety Notes

- Never commit `.env`, SSH private keys, OAuth tokens, tunnel tokens, or full connector URLs containing secret path tokens.
- Do not publish a quick tunnel as a production app.
- Keep dangerous general-purpose shell tools private unless the user explicitly wants that risk.
- Prefer narrow write tools for public or agent-facing connectors.
