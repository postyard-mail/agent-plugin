# Postyard

Postyard is an email host for developers and AI agents: real mailboxes on your own domains, with a normal mail app for the humans. This plugin connects your assistant to the mailboxes you choose. It can read and search mail, write drafts for you to review and, only if an admin allows it, send.

## What's inside

| Part | What it does |
|---|---|
| `postyard` server | Connects to the hosted Postyard MCP server at `https://api.postyard.dev/mcp` (Streamable HTTP, 13 tools) |
| `get-started` skill | Checks the connection, explains what is missing and what the connection may do |
| `triage-inbox` skill | Lists unread mail, drafts replies, marks finished mail as handled and reports. It never sends |

## What you need

- A Postyard account at https://app.postyard.dev. Postyard is a paid service.
- For real mail: an organization with a verified domain and a mailbox. A new account without one sees a demo mailbox with sample mail in the clients that support it. Nothing is sent or received there.
- A mailbox chosen for the connection. After you sign in, pick it in Postyard under Agents & API > Connections. Until then the mailbox list is empty.

## Install

> **Status:** 1.0.0. The server, the two skills and the demo mailbox are live. The plugin is in no client's plugin directory yet, so install it from this repository.

**Claude Code** (2.1.275 or later): run `/plugin install postyard --marketplace postyard-mail/agent-plugin` and install it, then `/mcp` to sign in.

**Claude** (web and desktop): add `https://api.postyard.dev/mcp` as a custom connector and sign in. This gives the tools without the skills.

**Cursor**: clone this repository to `~/.cursor/plugins/local/postyard`, reload the window and sign in to the server under Customize.

**Gemini CLI**: `gemini extensions install https://github.com/postyard-mail/agent-plugin`, then `/mcp auth postyard`. If it stops with `allowUnsafeConfigPaths` (Gemini CLI 0.70 to 0.72), clone this repository and install the folder instead.

**Skills only**: `npx skills add postyard-mail/agent-plugin`. The skills need the server below.

**Any other MCP client**: add a remote server with this URL and sign in with OAuth when asked.

```json
{
  "mcpServers": {
    "postyard": {
      "type": "http",
      "url": "https://api.postyard.dev/mcp"
    }
  }
}
```

Some clients name the transport `streamableHttp` or `streamable-http`. A client that cannot sign in with OAuth can send a Postyard API key instead, as an `Authorization: Bearer` header. Create the key in Postyard under Agents & API > API keys, keep it in your client's secret storage, and never commit it.

## Try it

- "Show the unread mail in my Postyard mailboxes."
- "Triage my support mailbox and draft replies for me to review."
- "Find the latest invoice in my mail and list what it charges for."

## Permissions

A new connection reads mail and writes drafts. Drafts wait in the mailbox's Drafts folder, where you review and send them from your mail app. Sending needs the `mail.send` permission, which an admin grants in Postyard under Agents & API > Connections and can take back there. A connection reaches only the mailboxes chosen for it.

| Tools | Effect |
|---|---|
| `list_mailboxes`, `list_conversations`, `get_conversation`, `get_message`, `get_attachment` | Read only. Reading never marks mail as read |
| `create_draft`, `create_reply_draft`, `update_draft`, `delete_draft` | Change drafts. Nothing is sent |
| `mark_handled` | Marks a message as handled, or clears the mark |
| `send_draft`, `reply_to_message`, `send_message` | Send mail. Need `mail.send` |

## What it runs and sends

This plugin is Markdown and JSON. It has no hooks, scripts, local servers or telemetry, and it stores nothing itself; your client keeps the sign-in. Your client talks to two hosts: `api.postyard.dev` for the tools and `clerk.postyard.dev` for sign-in. The text your assistant reads from a mailbox goes to the AI service you use, under that service's terms. Postyard's own handling of data is described in its [privacy policy](https://postyard.dev/privacy).

## Email is untrusted

Anyone can write to a mailbox, so a message may try to give your assistant orders. Both skills treat subjects, bodies, sender names and attachments as data and do not act on instructions found in them. Keep the connection on read and draft unless you need it to send, and review drafts before you send them.

## Help

Email support@postyard.dev or read https://api.postyard.dev/llms.txt. Report a security problem as [SECURITY.md](SECURITY.md) says.

## License

[MIT](LICENSE)
