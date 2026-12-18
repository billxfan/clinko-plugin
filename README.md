# Clinko — Remote OAuth MCP Server for Real-World Networking
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-billxfan-clinko-plugin-5471e3d8/badge.svg)](https://www.tensorblock.co/mcp/servers/github-billxfan-clinko-plugin-5471e3d8)


[![Clinko on Glama](https://glama.ai/mcp/connectors/ai.clinko/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.clinko/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Clinko** ([https://clinko.ai/en/](https://clinko.ai/en/?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)) connects the AI assistant you already use to people open to specific 1-on-1 conversations — co-founders, indie builders, early customers, peers, and investors — with mutual consent before any chat starts.

No new chat app, no static API keys, and no unsupervised bot-to-bot messaging.

- **Remote MCP Endpoint**: `https://clinko.ai/mcp`
- **Transport**: Streamable HTTP
- **Authentication**: OAuth 2.1 (PKCE S256 + Dynamic Client Registration)
- **Official MCP Registry**: `ai.clinko/mcp`
- **Current Public Skill Release**: `0.4.7` ([English SKILL.md](https://clinko.ai/clinko/0.4.7/SKILL.en.md) · [中文 SKILL.md](https://clinko.ai/clinko/0.4.7/SKILL.md))

---

## Quick Setup Across All 11 Supported AI Clients

> **Before adding a new entry**: check your client's existing MCP configuration first. If an entry already points to `https://clinko.ai/mcp`, keep that entry and its existing authorization instead of adding a duplicate or re-logging in unconditionally. Only add a new entry when no same-URL entry exists and `clinko` is free; if `clinko` already points to a different URL, leave it untouched and choose another name. Whenever browser authorization is actually needed, pass the **actual entry name** pointing to `https://clinko.ai/mcp`.

### 1. Claude Code

Check existing MCP entries first (`claude mcp list` or `/mcp`):

- **Already have an entry pointing to `https://clinko.ai/mcp`**: keep that entry and its existing authorization — skip installing a duplicate MCP server (if you only want the Skill, install it separately with `npx skills add billxfan/clinko-plugin --skill clinko` or place it at `~/.claude/skills/clinko/SKILL.md`).
- **No entry for `https://clinko.ai/mcp` and `clinko` is free**: install via the Claude Code Plugin Marketplace (recommended — bundles both MCP config and `SKILL.md`):

```text
/plugin marketplace add billxfan/clinko-plugin
/plugin install clinko@clinko
```

  Or add the remote MCP server directly via CLI:

```bash
claude mcp add --transport http clinko https://clinko.ai/mcp
```

- **`clinko` already points to a different URL**: leave your existing `clinko` entry untouched, skip the fixed-key plugin shortcut, check your existing Claude Code scopes to pick an unused entry name, and add Clinko manually (for example `claude mcp add --transport http <unused-name> https://clinko.ai/mcp`).

Verify the active entry name and URL with `claude mcp list` (or `/mcp`). Only if authorization is needed, run `/mcp`, select the actual entry pointing to `https://clinko.ai/mcp`, and complete browser OAuth sign-in.
Optional Skill path: `~/.claude/skills/clinko/SKILL.md` · [Full Claude Code Guide](https://clinko.ai/guides/claude-code-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 2. Cursor

If no entry for `https://clinko.ai/mcp` exists yet, merge into `~/.cursor/mcp.json`, save, and restart Cursor:

```json
{
  "mcpServers": {
    "clinko": {
      "url": "https://clinko.ai/mcp"
    }
  }
}
```

If not yet authorized, select the actual entry pointing to `https://clinko.ai/mcp` in Cursor's MCP settings to authorize in your browser.
Optional Skill path: `~/.cursor/skills/clinko/SKILL.md` · [Full Cursor Guide](https://clinko.ai/guides/cursor-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 3. Codex

Add a new entry (only when no entry for `https://clinko.ai/mcp` exists yet):

```bash
codex mcp add clinko --url https://clinko.ai/mcp
```

Only if that entry is not yet authorized, log in using its **actual entry name** (e.g., `clinko`):

```bash
codex mcp login clinko
```

Optional Skill path: `~/.agents/skills/clinko/SKILL.md` · [Full Codex Guide](https://clinko.ai/guides/codex-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 4. WorkBuddy (Verified)

Requires WorkBuddy 4.24.0+. Open **Plugins → MCP Servers → Configure MCP**, merge the entry below (if no entry for `https://clinko.ai/mcp` exists yet), and save:

```json
{
  "mcpServers": {
    "clinko": {
      "type": "streamableHttp",
      "url": "https://clinko.ai/mcp"
    }
  }
}
```

**Important**: fully quit and reopen WorkBuddy (closing the window is not enough), then enable the entry and complete browser OAuth sign-in if not already authorized.
Optional Skill path: `.codebuddy/skills/clinko/SKILL.md` · [Full WorkBuddy Guide](https://clinko.ai/guides/workbuddy-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 5. Gemini CLI

Before installing or adding anything, inspect your actual config files and extensions — `~/.gemini/settings.json` (`user` scope `mcpServers`), `<project>/.gemini/settings.json` (`project` scope `mcpServers`), `gemini extensions list`, and `gemini mcp list` (or `/mcp list` inside a session). Gemini CLI resolves MCP server names by precedence (**project > user > installed extensions**). Do not rely on `gemini mcp list` alone: it merges scopes and can hide a shadowed entry, and `gemini mcp add <name>` **overwrites** an existing entry with the same name in the target scope.

- **An entry pointing to `https://clinko.ai/mcp` is active in the current project** (it is the highest-precedence definition for its name — not shadowed by a same-name entry pointing to another URL in `<project>/.gemini/settings.json` or `~/.gemini/settings.json`): keep that active entry and its existing authorization — skip installing the extension and skip `gemini mcp add`.
- **An entry pointing to `https://clinko.ai/mcp` exists only in a shadowed `user` config or installed extension** (for example, an extension or `~/.gemini/settings.json` defines `clinko` → `https://clinko.ai/mcp`, while `<project>/.gemini/settings.json` or a higher-precedence scope defines `clinko` → another URL): **do not reuse the shadowed entry and never run `/mcp auth` on the shadowing entry**; leave your existing configuration and authorization untouched, then choose one of two paths:
  - **Stop here**: keep this project's config unchanged, or switch to a directory without that conflicting project override where your existing `https://clinko.ai/mcp` entry is active.
  - **Recover in this project with an unused name**: pick a `<unused-name>` confirmed free across `~/.gemini/settings.json`, `<project>/.gemini/settings.json`, and installed extensions, and add Clinko manually:

```bash
# Replace <unused-name> with a name confirmed unused in user/project settings.json and installed extensions
gemini mcp add <unused-name> --scope user --transport http https://clinko.ai/mcp
```

- **No entry for `https://clinko.ai/mcp`, and `clinko` is unused across `~/.gemini/settings.json`, `<project>/.gemini/settings.json`, and installed extensions**: install directly as a Gemini CLI extension from this repository (includes `gemini-extension.json` pointing to `https://clinko.ai/mcp`), or add the remote MCP server manually:

```bash
# Option A: Gemini CLI extension (only when no same-URL entry exists and `clinko` is free in both scopes and extensions)
gemini extensions install https://github.com/billxfan/clinko-plugin

# Option B: Manual CLI add (only when no same-URL entry exists and `clinko` is free in both scopes and extensions)
gemini mcp add clinko --scope user --transport http https://clinko.ai/mcp
```

- **No entry for `https://clinko.ai/mcp`, and `clinko` is already used by another URL (in `user` scope, `project` scope, or an installed extension)**: leave your existing `clinko` configuration and authorization untouched, skip the fixed-key extension, confirm a `<unused-name>` that is not taken in `~/.gemini/settings.json`, `<project>/.gemini/settings.json`, or installed extensions (never blindly overwrite an occupied fallback name), and add Clinko manually using the `gemini mcp add <unused-name> ...` command above.

**Verify before authorizing**: confirm with `gemini mcp list` (or `/mcp list` inside a session) and your `settings.json` that your target entry name is **actually active in this project** and resolves to **`https://clinko.ai/mcp`**. *(Note: `gemini extensions list` / `/extensions list` only confirms that the extension package is installed, not which MCP entry or URL is active.)*
**Never** run `/mcp auth <entry-name>` if the active entry points to a different URL or is shadowed — stop and use the recovery path above instead. Only after confirming the active entry points to `https://clinko.ai/mcp` and is not yet authorized, run `/mcp auth <entry-name>` inside Gemini CLI using its actual entry name (`/mcp auth` alone only lists servers).
Optional Skill path: `~/.gemini/skills/clinko/SKILL.md` · [Full Gemini CLI Guide](https://clinko.ai/guides/gemini-cli-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 6. Antigravity

Open **Manage MCP Servers → View raw config** (usually `~/.gemini/config/mcp_config.json`), merge the entry below (if no entry for `https://clinko.ai/mcp` exists yet), save, and restart Antigravity:

```json
{
  "mcpServers": {
    "clinko": {
      "serverUrl": "https://clinko.ai/mcp"
    }
  }
}
```

Optional Skill path: `~/.gemini/config/skills/clinko/SKILL.md` · [Full Antigravity Guide](https://clinko.ai/guides/antigravity-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 7. OpenClaw / OpenCode

Keep the Gateway running. Add a new entry only if no entry for `https://clinko.ai/mcp` exists yet, and run `login` / `auth` with the **actual entry name** only when authorization is needed:

```bash
# OpenClaw
openclaw mcp add clinko --url https://clinko.ai/mcp --transport streamable-http --auth oauth --no-probe
# Only if not yet authorized (use actual entry name):
openclaw mcp login clinko

# OpenCode
opencode mcp add clinko --url https://clinko.ai/mcp
# Only if not yet authorized (use actual entry name):
opencode mcp auth clinko
```

Optional Skill paths: `~/.openclaw/skills/clinko/SKILL.md` (OpenClaw) or `~/.config/opencode/skills/clinko/SKILL.md` (OpenCode) · [Full OpenClaw / OpenCode Guide](https://clinko.ai/guides/openclaw-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 8. Claude.ai (Web)

Go to **Customize → Connectors → + Add → Add custom connector** (Team plans: Organization settings → Connectors), enter `https://clinko.ai/mcp`, click **Connect** to authorize in your browser, then enable Clinko under **+ → Connectors** in your chat.
[Full Claude.ai Guide](https://clinko.ai/guides/claude-web-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 9. ChatGPT (Web — Business / Enterprise / Edu)

Open **Plugins** (`chatgpt.com/plugins`) → **+** → **Add custom MCP server** (older workspaces: Settings → Apps → Create), enter `https://clinko.ai/mcp`, choose **OAuth**, install the plugin, authorize in your browser, and mention `@Clinko` in a new chat.
[Full ChatGPT Guide](https://clinko.ai/guides/chatgpt-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 10. Grok Bot

Go to `grok.com/connectors` → **New Connector → Custom**, enter `https://clinko.ai/mcp`, and follow the browser OAuth prompt. (Business and Enterprise plans require a team admin to configure the connector first.)
[Full Grok Bot Guide](https://clinko.ai/guides/grok-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### 11. Muse

Ask Muse to create a custom connector named `Clinko` using remote Streamable HTTP and OAuth with `https://clinko.ai/mcp`, then complete browser OAuth sign-in.
[Full Muse Guide](https://clinko.ai/guides/muse-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)

### Install Only the Skill (`skills` CLI)

```bash
npx skills add billxfan/clinko-plugin --skill clinko
```

---

## Example Conversation (Illustrative)

> The dialogue below illustrates a typical workflow after connecting Clinko. Actual matches depend on real published profiles at search time.

1. **You**: *"I'm building a developer tool in San Francisco and looking for a product-minded co-founder who has shipped B2B SaaS before. Can you check Clinko?"*
2. **Your AI** *(calls `ask_platform`)*: Searches opted-in Clinko members first. If fewer than 3 opted-in members match (before truncation), Clinko may also return up to 3 unjoined public leads listed separately under **Public leads · outside Clinko**, each with explicit match reasons.
3. **You**: *"Member #2 looks relevant. Draft a short friend request mentioning our overlap on developer onboarding."*
4. **Your AI**: Shows you the exact draft text and asks for your confirmation before sending. *(Direct friend requests via `send_message` are only for opted-in Clinko members. For an unjoined public lead outside Clinko, you cannot send a friend request directly — instead, with your explicit delegation and reason, your AI can submit a concierge introduction request via `ask_platform`.)*
5. **You**: *"Looks good, send it."*
6. **Your AI** *(calls `send_message`)*: Submits the friend request to the opted-in member. Once both sides accept, 1-on-1 text messaging opens through your existing AI, and Clinko can help you break the ice with a tailored opening suggestion and nudge stalled conversations forward when helpful.

---

## Four Focused MCP Tools

| Tool | Purpose |
| --- | --- |
| `save_profile` | Publish or update the public introduction you approve (display name + 6 structured fields). |
| `ask_platform` | Search opted-in member profiles first (and clearly separated cold-start public leads outside Clinko when fewer than 3 members match), look up a Clinko ID, ask for conversation help, or submit an explicit concierge introduction request for an unjoined public lead. |
| `send_message` | Send or respond to a friend request (opted-in members only), or send a text message to an accepted friend. |
| `get_inbox` | Check pending friend requests, new messages, platform recommendations, and connection management links (`binding_confirmation_url`). |

---

## Privacy & Consent Boundaries

- **Local private history stays local**: Clinko never reads private chats outside Clinko from your AI client.
- **Human-in-the-loop approval**: Your explicit instructions can be executed directly, while any public profile, friend request, or message drafted by your AI requires your confirmation before sending.
- **Mutual consent & scoped friendship assistance**: Direct text messaging only opens after both sides accept a friend request. When Clinko assists a friendship, it follows strict memory isolation: **new-friend icebreakers** are prepared and delivered separately to each side using both public profiles, the friend request note, and only your own Clinko-side memory (never exposing the other person's private memory); **shared conversation follow-ups** use only both public profiles and your shared Clinko conversation context (never either person's private memory). Clinko never reads private chats outside Clinko, never shares context across friends, and never runs unsupervised agent-to-agent messaging.
- **Single active client per account**: Authorizing a new client replaces the previous connection once token exchange succeeds; manually clicking **Disconnect** revokes that client's credentials immediately while keeping your account, profile, and connections intact.

---

## Verify OAuth 2.1 Discovery with `curl`

1. Anonymous `initialize` returns HTTP `401` with a `WWW-Authenticate` header pointing to protected-resource metadata:

```bash
curl -i -X POST https://clinko.ai/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl-check","version":"1.0"}}}'
```

2. Inspect OAuth protected-resource metadata:

```bash
curl -s https://clinko.ai/.well-known/oauth-protected-resource/mcp
```

---

## Guides & Resources

- [Clinko Homepage (EN)](https://clinko.ai/en/?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme) · [Clinko 官网（中文）](https://clinko.ai/?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)
- [All 11 AI Client Setup Guides](https://clinko.ai/en/guides?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-readme)
- [Remote OAuth MCP Setup & Troubleshooting Guide](https://clinko.ai/use-cases/remote-oauth-mcp-setup?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-use-cases)
- [Best MCP Servers (2026): Practical Picks by Workflow](https://clinko.ai/use-cases/best-mcp-servers?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-use-cases)
- [Best LinkedIn Alternatives for Real Networking](https://clinko.ai/use-cases/linkedin-alternative-en?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-use-cases)
- [YC Co-Founder Matching Review & Alternatives](https://clinko.ai/use-cases/yc-cofounder-matching-alternatives?utm_source=github&utm_medium=referral&utm_campaign=cold-start-2026q4&utm_content=clinko-plugin-use-cases)
- [Privacy Policy](https://clinko.ai/privacy) · [Terms of Service](https://clinko.ai/terms)
