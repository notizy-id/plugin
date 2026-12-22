# Notizy plugin for Claude

Manage your [Notizy](https://notizy.id) workspace by asking Claude. Notizy is a customer messaging inbox for WhatsApp, Messenger, Instagram, Telegram and live chat, with AI agents that answer your customers.

## Install

In Claude Code:

```
/plugin marketplace add notizy-id/plugin
/plugin install notizy@notizy-id
```

Then run `/mcp`, choose **notizy** and sign in. You need a Notizy account and must be an admin of the organization you connect.

## What you can ask

| Skill | Example |
| --- | --- |
| `/notizy:set-up-ai-agent` | "Create an AI agent for my store from example.com" |
| `/notizy:improve-ai-agent` | "Which questions could my AI agent not answer this week? Help me fix them" |
| `/notizy:broadcast` | "Tell customers tagged VIP about Friday's sale" |
| `/notizy:report` | "How did customer service go this week?" |

You don't have to type the skill's name. Claude also has the Notizy tools for everything else, such as replying to a conversation, tagging contacts, or editing quick replies.

## Good to know

- **It acts on your real workspace.** Messages and broadcasts reach real customers and can cost money. The skills tell Claude to show you the text and recipients first; also read what Claude asks you to approve.
- **Testing an AI agent uses AI credits**, the same as a real answer.
- **What Claude reads:** the conversations, contacts and settings your request needs are sent to Claude. The plugin itself runs no code on your computer; it only connects to `https://api.notizy.id/mcp`.
- **Disconnect** at any time in Notizy under Settings → API by deleting the connection's key.

## Other AI assistants

Any assistant that supports remote MCP servers can connect to `https://api.notizy.id/mcp`. The skills in this repository are for Claude.

## Support

support@notizy.id · [Privacy policy](https://notizy.id/privacy-policy) · [Terms](https://notizy.id/terms)
