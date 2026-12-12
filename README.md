# Yamy for AI agents

Use Yamy to choose a meal at a restaurant. The plugin reads a location’s menu, suggests dishes and pairings, and helps with a follow-up course. Hosts that support interactive MCP Apps can show a visual dish card. The connector cannot order food, make a reservation or take a payment.

## Connect Yamy

**For a chat app**, use the read-only remote MCP server. Copy the complete address, including the path.

```text
https://yamy-agent-mcp.vercel.app/api/mcp
```

**For a coding agent**, use this GitHub repository as a plugin marketplace. The plugin includes the [dining skill](skills/yamy/SKILL.md) and the server connection. No local server or restaurant credentials are needed.

| Agent | How to connect |
| --- | --- |
| ChatGPT | In an eligible workspace, use the [developer connection flow](https://developers.openai.com/plugins/deploy/connect-chatgpt) with the MCP URL. Workspace admins can also [import from GitHub](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github). |
| Claude | In [Connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp), add a custom connector named Yamy using the MCP URL. |
| Grok Bot | Under [Connect apps](https://docs.grok.com/grok-bot/computer-and-apps), add a custom connector named Yamy. Choose Remote HTTPS and enter the MCP URL. Use the remote connection for [inline cards](https://docs.grok.com/grok-bot/mcp). |
| Meta Muse | In a fresh chat, provide the public MCP URL and the restaurant ID. Ask Muse to use only Yamy menu data and show photo cards. Direct access worked in one session. Muse generated the cards itself. Its [custom connector flow](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/) did not register this URL as a persistent connector in that test. |
| Other MCP clients | Choose Streamable HTTP and paste the MCP URL. Interactive cards depend on the client. |

These are setup paths. Store availability, workspace permissions and visual support vary by host.

### Claude Code

Run these commands in a terminal, then open a fresh session.

```sh
claude plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
claude plugin install yamy@yamy
claude plugin list
```

### Codex

```sh
codex plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
codex plugin add yamy@yamy
codex plugin list
```

Look for `yamy@yamy` in the installed list. Approve the read-only connection if prompted. Both clients use [the same marketplace](.claude-plugin/marketplace.json).

## One installation

Both manifests connect to the same Yamy service. You only need one installation. The skill checks the tools available in your session. The original service supports a known restaurant and a recommendation card. Where `search_restaurants` is available, the same plugin can compare locations and open visual menus directly. Availability varies by deployment and host.

## Try it

Use a restaurant’s Yamy QR code or [open the example handoff](https://yamy-agent-mcp.vercel.app/maison). After connecting, try this in a new conversation.

> Use Yamy at Maison des Princes (maison_des_princes). I’d like something light. Show me the dishes with their photos and prices.

Check the restaurant and address. Open a dish, then ask for dessert in the same conversation. A client that returns only text has not verified the interactive experience.

## What the agent sends

Send only the restaurant ID, relevant preferences or restrictions and previously selected dish IDs. Yamy receives these inputs to look up the menu. The client may load photos from Yamy’s image CDN. Keep private conversation history and account credentials out of tool inputs. Review the [privacy policy](https://yamy.ai/privacy).

Ask restaurant staff about uncertain ingredients, required changes and cross-contact. A missing allergen entry does not establish safety.

## License

The plugin files are available under the [MIT license](LICENSE). This repository contains the client configuration and skill. The hosted menu service runs separately.
