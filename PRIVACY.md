# Tesserae — Privacy Policy

**Last updated: March 2026**

---

## Summary

Tesserae is a Chrome extension that extracts content from your open browser tabs and makes it available to an AI assistant. Your data stays in your browser. Tesserae has no servers that receive, store, or process your data. The only external service your data reaches is the LLM provider you configure (OpenAI or Anthropic), using your own API key.

---

## What data Tesserae collects

Tesserae extracts the following from your open browser tabs:

- **Web pages:** Readable text content from the page DOM.
- **Google Docs:** Full document text via Google's built-in export endpoints (the same mechanism as File > Download > Markdown).
- **Google Sheets:** Spreadsheet data via Google's built-in export endpoints (CSV format).
- **Tab metadata:** Title, URL, creation time, last viewed time, and view count for each tab.

Tesserae also stores:

- **Conversation history:** Your chat messages and AI responses, including which tabs the AI accessed.
- **Settings:** Your selected LLM provider, model preference, and configuration parameters.
- **API key:** Your LLM provider API key, stored in Chrome's local storage (persists across browser restarts and extension reloads).

## Where your data is stored

All data is stored locally in your browser using Chrome's built-in storage APIs:

- **IndexedDB** for tab content, metadata, and conversation history.
- **Chrome local storage** for your API key, configuration, and preferences.

Tesserae does not operate any servers, databases, or cloud infrastructure that receive or store your data.

## What leaves your browser

**LLM API calls.** When you chat with Tesserae, your messages and the content of tabs the AI reads are sent to the LLM provider you configure (OpenAI or Anthropic) via their API using your own API key. This is a direct connection between your browser and the provider's API — Tesserae does not proxy, intercept, or log these requests.

What is sent in each API call:

- Your chat message
- Conversation history (subject to context window management)
- Tab content that the AI requests via tool calls
- The system prompt and tool definitions

What is **not** sent:

- Your API key is used for authentication only — it is not included in message content
- Tabs the AI does not request are never sent
- Your full browsing history is never sent — only content from specific tabs the AI reads during a conversation

**Remote configuration.** On startup and periodically, Tesserae fetches a configuration file from GitHub Pages (`github.io`). This file contains the AI system prompt, tool definitions, and default parameter values. This is a read-only fetch — no user data is sent with the request.

## Optional features with additional data flows

### Assistant account (V1.1)

If you connect a personal Google account as your Tesserae assistant, the extension authenticates that account via Google OAuth and makes Google Drive and Docs API calls directly from your browser to Google's servers. This enables richer document reading and real-time editing of shared Google Docs.

- The OAuth token is stored locally in Chrome's encrypted storage.
- API calls go directly from your browser to Google — not through Tesserae servers.
- Only documents you explicitly share with the assistant account are accessible.


## What Tesserae does not do

- **No Tesserae accounts.** There is no sign-up, no login, no user profile on our end.
- **No analytics or telemetry.** Tesserae does not track usage, collect crash reports, or send any behavioral data.
- **No advertising.** No ad networks, no tracking pixels, no data monetization.
- **No data sharing.** Your data is never shared with, sold to, or accessible by third parties — other than the LLM provider you explicitly configure.
- **No server-side storage.** Tesserae operates no backend infrastructure that stores user data. (The MCP relay, when enabled, is a stateless transport layer.)

## Data retention

- **Open tabs:** Content is retained in IndexedDB as long as the tab is open.
- **Closed tabs:** Content is retained for a configurable period (default: 30 days, range 1–365 days) and then automatically deleted.
- **Storage cap:** A configurable storage limit (default: 512 MB) evicts the oldest closed-tab content when exceeded.
- **Conversations:** Chat history is stored locally until you delete a thread.
- **Uninstall:** When you uninstall Tesserae, Chrome deletes all extension storage — IndexedDB, local storage, and encrypted storage. Nothing persists.

## Permissions

Tesserae requests the following Chrome permissions:

| Permission | Why |
|---|---|
| `tabs` | Read tab metadata (title, URL, status) to build the AI's context index |
| `tabGroups` | Include tab group names in context |
| `scripting` | Extract page text and Google Docs/Sheets content |
| `storage` | Store content, settings, and conversations locally |
| `sidePanel` | Render the chat interface |
| `alarms` | Schedule background tasks (content refresh, storage cleanup) |
| `identity` | OAuth for the optional assistant account |
| `contextMenus` | Right-click menu to send content to Tesserae |
| `webNavigation` | Track navigations for proactive context detection |
| `idle` | Detect idle/return for proactive collaboration |
| `<all_urls>` | Extract text from any web page (your tabs span all sites) |

## Your controls

- **Delete conversations** individually from the thread list.
- **Adjust retention** — change how long closed-tab content is kept (1–365 days).
- **Adjust storage cap** — set the maximum local storage (100–2000 MB).
- **Disconnect assistant account** at any time from settings.
- **Disconnect MCP relay** at any time from settings.
- **Disable proactive mode** — stop all ambient observation and proactive AI messages.
- **Uninstall** — removes all data from your browser immediately.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a new "Last updated" date. Material changes will be noted in the extension's release notes on the Chrome Web Store.

## Contact

For privacy questions or concerns: [open an issue on GitHub](https://github.com/garris/Tesserae/issues).
