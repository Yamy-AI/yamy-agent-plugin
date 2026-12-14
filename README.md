# Yamy

**Decide what to order faster with your AI agent.**

Open the menu in your chat to compare dishes, see photos and prices, and ask what fits your budget. Start with the restaurant’s name or the link from its Yamy QR code.

[On your phone](#on-your-phone) · [Choose your agent](#choose-your-agent) · [Try a menu](#try-a-menu) · [Get help](#support)

## On your phone

**Already connected to Yamy in Claude?** On iPhone or Android, open the Claude app with that same account. Start a new chat and paste the link from the restaurant’s QR code, or ask by name.

> Use Yamy to show me the menu at Maison des Princes, 9 E 53rd St. I’d like something light. Show me photos and prices.

Tap a dish for details. Go back and ask “What dessert goes with that?” in the same chat. If you see only text, check that Yamy is enabled in [Claude](#claude). [Claude supports interactive connectors on phones](https://support.claude.com/en/articles/13454812-use-interactive-connectors-in-claude). We’ve seen Yamy’s menu cards in Claude chats on a phone and on the web.

**Using ChatGPT?** Yamy does not have a public directory listing yet. [OpenAI requires the web for custom MCP setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). The [web test](#chatgpt) and desktop import do not establish mobile access. You don’t need to download a ZIP or install a command-line tool on your phone.

## Choose your agent

| Agent | How to connect | What to expect |
| --- | --- | --- |
| [ChatGPT](#chatgpt) | Custom MCP server on the web | Requires an eligible workspace and permission. No public Yamy listing yet. |
| [Claude](#claude) | Custom web connector | In-chat menu cards on a phone and the web. Full menu and dessert follow-up confirmed on the web. |
| [Grok Bot](#grok-bot) | Remote HTTPS connector on desktop | Experimental. Current visual menu support is unconfirmed. |
| [Meta Muse](#meta-muse) | Ask Muse about a custom connector | Experimental. Direct MCP support is unconfirmed. |
| [Instinct](#instinct) | No documented installation path | Unavailable for now. |
| [Codex](#codex) | Install from this GitHub repository | Yamy plugin 0.2.2. Start a new session after installation. |

## Connection settings

Use **Yamy** as the name, **Streamable HTTP** as the transport and **No authentication** for public menus. Copy this server URL, including the path.

```text
https://mcp.yamy.ai/api/mcp
```

Public menu access is read-only. You don't need a Yamy account, API key or local server. If your agent asks for credentials for this URL, stop and check the connection settings.

## Check the connection

Start a fresh chat with Yamy selected. Ask for a restaurant by name first, then [try its menu](#try-a-menu).

- **Only four tools show up.** Check that your saved server URL matches the one above. Refresh the tool list if your agent offers that option, then start a new chat. Look for `search_restaurants` to confirm restaurant discovery is available.
- **Five tools show up.** This is expected in Claude. The sixth action, `browse_menu`, runs when you select **Full menu** inside a dish card.
- **You see text without dish cards.** Check that you connected the remote HTTPS server in a host that displays interactive MCP apps. A text reply alone cannot confirm the menu opened.

## Try a menu

Select Yamy in a new chat. Start with a restaurant name, or paste the link from a Yamy QR code. Here’s a [menu you can try](https://yamy.ai/places/united%20states/ny/new%20york/maison_des_princes).

> Use Yamy to open https://yamy.ai/places/united%20states/ny/new%20york/maison_des_princes. Show a few light mains with photos and prices. No alcohol. Keep dinner within 36 including 8.875% tax and a 20% tip on the pre-tax price.

Choose a main from the photos, then ask in the same chat.

> I’ll take La Louisiane. Which desserts fit the same dinner budget? Show the photos and a combined meal estimate with your pick.

Use a dish from the current menu if the selection has changed. The budget covers the main and one dessert together. The example uses a tax rate and tip you supply. You can also ask for a subtotal before tax and tip.

In Claude web, tap the meal total to see the breakdown and how much of the budget remains. Select **Full menu** to explore other dishes.

## ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins) on the web in the intended workspace. Select **Add** → **Add custom MCP server**.
2. Enter **Yamy**, choose **Server URL**, paste the [connection settings](#connection-settings) URL and select **No authentication**.
3. Review the permissions and risk notice. If you agree, select **Create as a plugin** and complete setup.
4. Install the resulting plugin. Start a new chat, type `@` and select **Yamy**. [Try a menu](#try-a-menu).

If the option is missing, check your workspace permissions. Business requires an admin or owner. Enterprise and Edu can delegate access.

**Already see Yamy marked Desktop only?** An [imported plugin](https://learn.chatgpt.com/docs/enterprise/plugin-management) can carry this label even when it uses a remote server. You can keep that installation for desktop chats. For web chats, use the custom MCP connection above. If you already have a web connection, refresh its tools before creating another one. A desktop-only installation cannot run on mobile.

[OpenAI connection guide](https://developers.openai.com/plugins/deploy/connect-chatgpt) · [Workspace requirements](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [Plugin availability](https://learn.chatgpt.com/docs/plugins)

## Claude

<img src="assets/yamy.png" alt="Yamy" width="48" height="48">

If you already connected Yamy on the web, open [a new Claude chat](https://claude.ai/new) on the same account and [ask about a menu](#on-your-phone). For a first connection, add the remote server on the web. No ZIP or API key is needed.

1. Open [Plugins](https://claude.ai/plugins) in Claude. Choose **Add** → **Add custom connector**. On a managed plan, an authorized administrator may need to add it in **Organization settings → Connectors** first.
2. Paste `https://mcp.yamy.ai/api/mcp` and select **Continue**. Claude may fill in **Yamy MCP**. Set the name to **Yamy** and check that **No sign-in** is detected.
3. Select **Add**. Once Claude shows **Connected**, start a new chat and [try a menu](#try-a-menu). Review each request. **Allow once** lets you try a lookup without granting ongoing permission.

[Claude custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## Grok Bot

In the desktop app, open **Connect apps** → **Add a custom connector**. Name it **Yamy**, select **Remote HTTPS** and paste the [server URL](#connection-settings). Leave headers and OAuth fields empty. Choose **Add plugin**. Check that Yamy appears in the connected tools before you [try a menu](#try-a-menu).

Grok Bot supports interactive cards over a remote connection. A local command cannot display them. Custom connectors have no marketplace installation link, so add the URL directly. Opening a draft in Grok Bot does not install Yamy.

[Draft links and installation limits](https://docs.grok.com/grok-bot/deep-links) · [Grok Bot setup](https://docs.grok.com/grok-bot/computer-and-apps) · [MCP support](https://docs.grok.com/grok-bot/mcp)

## Meta Muse

[Meta's connector guide](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/) describes asking Muse to create a connector. We haven't confirmed that Muse can save a direct Yamy connection. To check, ask in a fresh chat.

> Can you connect directly to Yamy's read-only remote MCP server at https://mcp.yamy.ai/api/mcp using Streamable HTTP without authentication? Only add it if you support that connection directly. Don't create a wrapper, run code or request credentials.

Check for Yamy in the connector list before you [try a menu](#try-a-menu). A single menu lookup doesn't establish a saved connection.

## Instinct

We haven't found a public [Instinct](https://instinct.com/) guide for adding external MCP servers or a Yamy listing. There is no supported installer to run. Use another agent from the [table](#choose-your-agent) for now.

## Codex

Use the [Codex plugin CLI](https://developers.openai.com/codex/plugins) to install from this repository.

```sh
codex plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
codex plugin add yamy@yamy
codex plugin list
```

Start a new session, confirm Yamy appears in the connected tools and [try a menu](#try-a-menu).

<details>
<summary>Claude Code CLI</summary>

For the Claude chat app use the [Claude connector instructions](#claude) above. For Claude Code, run these commands.

```sh
claude plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
claude plugin install yamy@yamy
claude plugin list
```

</details>

## Support

**Yamy is missing from chat.** Follow the [setup for your agent](#choose-your-agent) in the workspace where you plan to chat. In ChatGPT, a plugin marked **Desktop only** won't appear in web chats. If you already have a web connection, refresh it and start a fresh chat.

**You see text, missing photos or fewer tools.** [Check the connection](#check-the-connection) and [try the example menu](#try-a-menu). If the example works, a particular dish may lack a photo. An agent that only displays text can't show interactive cards.

**The restaurant or price looks wrong.** Check the name and address before choosing a dish. Open the restaurant's own Yamy menu link if you have it. Some locations and specials may be unavailable. Confirm current prices with the restaurant. Yamy helps you decide and can't place an order or edit a menu.

To disconnect, remove Yamy in your agent's plugin or connector settings. The public menu never needs a password.

For help, email [support@yamy.ai](mailto:support@yamy.ai) with the public restaurant name and location, your agent and what went wrong. Leave out private chats, health details, saved preferences and credentials.

[Privacy](https://yamy.ai/privacy) · [License](LICENSE)
