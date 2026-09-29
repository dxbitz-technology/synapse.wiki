# Endpoints

Replace `https://<site>` with the HTTPS address of your Frappe site. Synapse does not provide a shared hosted endpoint.

## MCP connection

This is the same endpoint for all compatible MCP clients. There are no separate Claude or ChatGPT URLs or provider settings.

```text
https://<site>/api/method/synapse.mcp.handle_mcp
```

Send JSON-RPC 2.0 requests using `POST` with `Content-Type: application/json`. Supported methods are `initialize`, `ping`, `tools/list` and `tools/call`. Notifications return HTTP 202. Tool calls and visibility depend on Synapse Settings, the user's profiles and Frappe permissions.

Authenticate using Frappe OAuth (`Authorization: Bearer <access_token>`), API credentials (`Authorization: token <api_key>:<api_secret>`), or an authenticated Frappe session. Browser sessions remain subject to Frappe's CSRF checks. Use your client's credential settings; do not put credentials in URLs.

An unauthenticated request returns HTTP 401 with a `WWW-Authenticate` header pointing to protected-resource metadata. An authenticated GET returns HTTP 405. This endpoint does not provide a GET event stream.

Example initialization body:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {},
    "clientInfo": {"name": "my-client", "version": "1.0"}
  }
}
```

## OAuth discovery

These routes belong to Frappe. Enable the corresponding metadata options in OAuth Settings. Enable dynamic client registration only when needed by your client. Prefer the URLs returned by the site's metadata, especially when using an external authorization server.

| Purpose | Path on your site |
| --- | --- |
| Protected-resource metadata | `/.well-known/oauth-protected-resource` |
| Authorization-server metadata | `/.well-known/oauth-authorization-server` |
| Authorization and login | `/api/method/frappe.integrations.oauth2.authorize` |
| Token exchange and refresh | `/api/method/frappe.integrations.oauth2.get_token` |
| Token revocation | `/api/method/frappe.integrations.oauth2.revoke_token` |
| Optional dynamic client registration | `/api/method/frappe.integrations.oauth2.register_client` |

Use GET for metadata and authorization, and POST for token exchange, revocation and client registration. Let the OAuth client manage redirect URIs, state and PKCE. Frappe OAuth tokens can authorize the user's wider Frappe API access, so use a dedicated user with suitable permissions.

## Desk routes and helpers

These are for the app interface. MCP clients use the single MCP endpoint above.

| Purpose | Path | Access |
| --- | --- | --- |
| Synapse console | `/app/synapse` | System Manager |
| Saved page | `/app/synapse-view/<name>` | Page read permission; page must be enabled |
| Connection details | `/api/method/synapse.api.connect_context` | Signed-in user |
| Saved page layout | `/api/method/synapse.api.get_page_layout?name=<name>` | Page read permission; page must be enabled |
| Readiness report | `/api/method/synapse.api.readiness_report` | System Manager |

The helpers return their result through Frappe's usual `message` response wrapper. URL-encode page names.

## Public documentation URLs

- [Documentation](https://github.com/dxbitz-technology/synapse/wiki/Documentation)
- [Privacy policy](https://github.com/dxbitz-technology/synapse/wiki/Privacy-Policy)
- [Endpoint reference](https://github.com/dxbitz-technology/synapse/wiki/Endpoints)
- [Terms of Service](https://github.com/dxbitz-technology/synapse/wiki/Terms-of-Service)
