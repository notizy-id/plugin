# Notizy plugin for AI assistants

Manage your [Notizy](https://notizy.id) workspace by asking the AI assistant you already use: ChatGPT, Claude, Codex, Copilot, Cursor, Antigravity, opencode and others. Notizy is a customer messaging inbox for WhatsApp, Messenger, Instagram, Telegram and live chat, with AI agents that answer your customers.

The plugin has two parts: a connection to Notizy (`https://api.notizy.id/mcp`) and four skills that guide the assistant through common jobs.

You need a Notizy account and must be an admin of the organization you connect. There is no key to copy: your assistant opens a browser page where you sign in and choose the organization.

## Install

### Claude Code

```
/plugin marketplace add notizy-id/plugin
/plugin install notizy@notizy-id
```

Then run `/mcp`, choose **notizy** and sign in.

### Codex

```bash
codex plugin marketplace add notizy-id/plugin
codex plugin add notizy@notizy-id
codex mcp login notizy
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add notizy-id/plugin
copilot plugin install notizy@notizy-id
```

### VS Code

Run **Chat: Install Plugin from Source** from the Command Palette and enter `https://github.com/notizy-id/plugin`.

### Google Antigravity

```bash
agy plugin install https://github.com/notizy-id/plugin
```

### opencode

```bash
opencode mcp add notizy --url https://api.notizy.id/mcp --global
opencode mcp auth notizy
npx skills add notizy-id/plugin --global --agent opencode
```

### ChatGPT and Claude on the web

Add a custom connector (in ChatGPT, a custom app) with the address `https://api.notizy.id/mcp`, then sign in. This gives the assistant the Notizy tools, without the skills. Whether you can add one depends on your plan.

### Any other assistant

- **Supports [Agent Plugins](https://agent-plugins.org/compatible-clients)** (Cursor, Kiro and others): install this repository as a plugin the way that assistant describes, or run `npx plugins add notizy-id/plugin`, which finds the supported assistants on your computer.
- **Supports remote MCP servers:** add `https://api.notizy.id/mcp`. For the skills, run `npx skills add notizy-id/plugin`.

## What you can ask

| Skill | Example |
| --- | --- |
| `notizy-set-up-ai-agent` | "Create an AI agent for my store from example.com" |
| `notizy-improve-ai-agent` | "Which questions could my AI agent not answer this week? Help me fix them" |
| `notizy-broadcast` | "Tell customers tagged VIP about Friday's sale" |
| `notizy-report` | "How did customer service go this week?" |

You don't have to type the skill's name. The assistant also has the Notizy tools for everything else, such as replying to a conversation, tagging contacts, or editing quick replies.

## Good to know

- **It acts on your real workspace.** Messages and broadcasts reach real customers and can cost money. The skills tell the assistant to show you the text and recipients first; also read what it asks you to approve.
- **Files on your device:** the assistant gives you a link to a Notizy page where you upload them. The link works for 1 hour, and whoever has it can add files, so don't share it.
- **Testing an AI agent uses AI credits**, the same as a real answer.
- **What the assistant reads:** the conversations, contacts and settings your request needs are sent to the AI assistant you use. The plugin itself runs no code on your computer; it only connects to `https://api.notizy.id/mcp`.
- **Disconnect** at any time in Notizy under Settings → API by deleting the connection's key.

## Support

support@notizy.id · [Privacy policy](https://notizy.id/privacy-policy) · [Terms](https://notizy.id/terms)
