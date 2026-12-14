# ChatGPT plugin package

`plugin.json` in this folder and the `mcp.json` below are the ChatGPT plugin (Agent Plugins format) submitted at
platform.openai.com/plugins. It uses the full connector (`/mcp`), so its skills are the repository's `full/skills/`, the
same ones the Cursor plugin uses. The root `skills/` belong to the Claude plugin, whose connector is the records address.

## Build the ZIP

Make a folder holding, at its top level:

1. `plugin.json` from this folder, and an `mcp.json` holding the text of the block under *mcp.json* below;
2. a copy of the repository's `full/skills/` folder, named `skills/`;
3. an `assets/` folder with the plugin icon from `.claude-plugin/` saved under the two names that `plugin.json` gives
   for `logo` and `composerIcon`.

Zip the folder's contents (not the folder itself) as `flowmingo-chatgpt-<version>.zip`, with the `version` from
`plugin.json`. Keep the ZIP in `dist/`, which git ignores: upload it, never commit it. Reviewer credentials go in the
OpenAI dashboard only, never in this folder.

(There is no build script on purpose: Claude's plugin directory refuses scripts from organisations it has not verified,
and holds a version whose text names an image file in a command.)

## mcp.json

It lives here as a code block, not as a file: Claude's plugin directory refuses a repository holding another tool's
list of MCP servers whose entry carries OAuth settings, and OpenAI's upload checker needs these. The endpoints match
https://mcp.flowmingo.ai/.well-known/oauth-authorization-server.

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "flowmingo": {
      "type": "streamable-http",
      "url": "https://mcp.flowmingo.ai/mcp",
      "extensions": {
        "com.openai": {
          "auth": {
            "type": "oauth",
            "client": { "mode": "dcr" },
            "authorizationUrl": "https://mcp.flowmingo.ai/oauth/authorize",
            "tokenUrl": "https://mcp.flowmingo.ai/oauth/token",
            "registrationUrl": "https://mcp.flowmingo.ai/oauth/register",
            "defaultScopes": ["read_hiring", "read_candidates", "write_pipeline", "invite_candidates"]
          }
        }
      }
    }
  }
}
```
