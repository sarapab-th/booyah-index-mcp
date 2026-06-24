# Submitting Booyah Index to awesome-mcp-servers

Repo to PR: <https://github.com/punkpeye/awesome-mcp-servers> (edit `README.md`)

## The exact line to add

Find the **🔎 Search & Data Extraction** category (or a Location/Maps category if one now exists — verify the live heading), and insert in correct **alphabetical** position, one line:

```
- [Booyah Index](https://github.com/sarapab-th/booyah-index-mcp) 📇 ☁️ - Free, AI-readable directory of 2,266 local businesses across 8 SE-Asian cities. Remote streamable-HTTP MCP (no auth/install): https://getbooyah.com/api/mcp · tools: search_places, get_place.
```

Legend: `📇` = TypeScript/JS · `☁️` = Cloud Service / remote (**use ☁️, not 🏠** — it's a hosted API, not a local server).

## Steps

1. Fork `punkpeye/awesome-mcp-servers`, branch `add-booyah-index`.
2. Add the line above in the right category, keeping strict **alphabetical order**, one server per line.
3. Commit, push, open a PR against `main`.
4. PR title: `Add Booyah Index (remote MCP, SE-Asia business directory)`
5. PR body (2–3 lines): what it does · remote streamable-HTTP, no auth/install · endpoint `https://getbooyah.com/api/mcp` · tools `search_places` + `get_place` · already in the official MCP registry as `com.getbooyah/booyah-index` v0.3.0 (signals legitimacy).
6. **Do NOT** add 🤖 to the title — that fast-track marker is only for bot-filed PRs.
7. Most common nit: the scope emoji. Confirm ☁️ (cloud), not 🏠 (local).

## Claiming the Glama listing (already auto-imported)

Booyah Index is already on Glama (auto-ingested from the official registry). Ownership is proven by the file served at:

<https://getbooyah.com/.well-known/glama.json>

```json
{ "$schema": "https://glama.ai/mcp/schemas/connector.json", "maintainers": [{ "email": "goyasapiens@gmail.com" }] }
```

The email must match your Glama account — sign in at glama.ai with `goyasapiens@gmail.com` to claim/edit the listing.
