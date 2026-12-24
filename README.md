# Yamy

**Decide what to order faster with your AI agent.**

Explore a restaurant’s menu in chat, see photos and prices, and ask what fits your budget. Start with the restaurant’s name or the link from its Yamy QR code.

[On your phone](#on-your-phone) · [Choose your agent](#choose-your-agent) · [Try a menu](#try-a-menu) · [Get help](#support)

## On your phone

**Claude** · [Connect Yamy on the web](#claude). Open a new chat in the Claude app with the same account and enable Yamy.

**ChatGPT** · If **Yamy Dining** already shows **Connected** on your phone, tap **Try in chat**. Otherwise, check [web setup and workspace access](#chatgpt). The separate desktop import doesn’t enable phone access.

Share the restaurant’s Yamy menu link or give its name and street address. Try asking for lunch.

> What would you recommend here? I’d like a savory main and dessert under 30 before tax and tip.

If a location card appears, check the address before continuing. Look for the restaurant name, the Yamy mark and a menu control. Tap a dish for details. You still order with the restaurant.

## Choose your agent

| Agent | How to connect | What to expect |
| --- | --- | --- |
| [Claude](#claude) | Custom connector on the web | Interactive menu tested on iPhone and web. |
| [ChatGPT](#chatgpt) | Remote connection in an eligible workspace | Interactive meal and full menu tested on iPhone with a private connection. Public installation is unverified. |
| [Meta Muse](#meta-muse) | Ask about a custom connector | Muse may use its own cards or text. |
| [Instinct](#instinct) | Check for remote connector support | Experimental. A preview may open from Messages. |
| [Grok Bot](#grok-bot) | Remote HTTPS connector on desktop | Experimental. Phone rendering is unconfirmed. |
| [Codex](#codex) | Install from this GitHub repository | Separate desktop plugin. Start a new session after installation. |

## Connection settings

Use **Yamy** as the name, **Streamable HTTP** as the transport and **No authentication** for public menus. Copy this server URL, including the path.

```text
https://mcp.yamy.ai/guest
```

Public menu access is read-only. You don't need a Yamy account, API key or local server. If your agent asks for credentials for this URL, stop and check the connection settings. A direct connector supplies the menu tools.

## Dining skills

The OpenAI and Claude plugin packages include the same three workflows. Choose dishes from one menu, plan a meal or check what the menu says about a dietary concern. To use the bundled files, install or update the plugin in a host that supports skills and start a new chat. Check the plugin's skill list for `choose-what-to-order`, `plan-my-meal` and `check-dietary-fit`.

Pasting the guest URL alone does not install these files. A compatible host can also discover skills from the service when offered. If both sources are available, use one copy per task. Keep the existing connection and refresh its tools before adding another. The host decides which skills to load and whether to show a widget.

## Check the connection

Start a fresh chat with Yamy selected and [ask about a meal](#try-a-menu). The number of actions in settings tells you what’s available. It doesn’t count requests.

- **Dinner planning or dietary checks are missing.** Confirm the [server address](#connection-settings), refresh the tools in your existing connection and start a new chat. Older connections may show only four or five tools.
- **Which tools should I see?** Yamy offers seven tools to your agent. Your app may show friendly names or group them. The eighth action, `browse_menu`, is available to the widget for menu browsing. Some apps list all eight in settings.
- **You see text without dish cards.** Check that you connected the remote HTTPS server in a host that displays interactive MCP apps. A text reply alone cannot confirm the menu opened.

| What you want to do | Tool |
| --- | --- |
| Find the restaurant you named | `search_restaurants` |
| Confirm the branch and menu details | `get_restaurant` |
| Get suggestions for your preferences | `find_dishes` |
| Plan several courses together | `plan_dinner` |
| Check what the menu says about a dietary need | `check_dish_fit` |
| See specific dishes | `render_recommendation` |
| Find another course to go with a dish | `next_course` |

## Try a menu

Select Yamy in a new chat. Paste the restaurant’s Yamy menu link or give its name and full street address. If you see a location card, confirm the address there. If it is wrong, share the correct menu link instead.

> Suggest a lighter main and a dessert from this menu. No alcohol. Keep the whole meal within 50 including 8% tax and a 20% tip on the pre-tax price.

Tap a dish to inspect it. Open **Expand menu** or **Full menu**, depending on your version. If you see **+**, tap it to save a possibility and **×** to remove it. A shortlist can include alternatives. Tell your agent which dishes go together when you want a total.

To change dessert, name the main in the same chat. Mention any changes to your restrictions.

> I’m keeping [main name]. Which dessert would fit the same budget with it? No alcohol.

Use your own rates or ask for a subtotal before tax and tip. Check the restaurant’s prices before ordering.

## What you share

Your agent can send Yamy the restaurant, search terms, dishes and preferences you provide, such as a budget, diet or allergy. The menu can share dishes you view or select with your agent. You can browse without sharing health details.

A menu check can flag a listed conflict or missing information. It cannot confirm how the kitchen prepares a dish or prevent cross-contact. If you have an allergy, confirm ingredients and preparation with restaurant staff.

[Menu help](https://mcp.yamy.ai/support) · [Privacy](https://yamy.ai/privacy)

## ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins) on the web in the intended workspace. Select **Add** → **Add custom MCP server**.
2. Enter **Yamy Dining**, choose **Server URL**, paste the [connection settings](#connection-settings) URL and select **No authentication**.
3. Review the permissions and risk notice. If you agree, select **Create as a plugin** and complete setup.
4. Install the resulting plugin. Start a new chat, type `@` and select **Yamy Dining**. [Try a menu](#try-a-menu).

If the option is missing, check your workspace permissions. Business requires an admin or owner. Enterprise and Edu can delegate access.

**Connected on an iPhone?** In **Yamy Dining**, tap **Try in chat** if available and send the [lunch request](#on-your-phone). A **Restaurant location** card asks you to confirm the address. On the meal card, look for tappable dishes and a menu control. Photos in a separate chat reply may come from ChatGPT itself.

**Already see Yamy marked Desktop only?** You can keep it for your desktop. On the web, check whether you already have a separate remote connection before adding one. Refresh its tools if needed. Reinstalling the desktop package does not enable mobile access.

[OpenAI connection guide](https://developers.openai.com/plugins/deploy/connect-chatgpt) · [Workspace requirements](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [Plugin availability](https://learn.chatgpt.com/docs/plugins)

## Claude

<img src="assets/yamy.png" alt="Yamy" width="48" height="48">

If you already connected Yamy on the web, open [a new Claude chat](https://claude.ai/new) on the same account and [ask about a menu](#on-your-phone). For a first connection, add the remote server on the web. No ZIP or API key is needed.

1. Open [Connectors](https://claude.ai/customize/connectors) in Claude. Choose **+ Add** → **Add custom connector**. On a managed plan, an authorized administrator may need to add it in **Organization settings → Connectors** first.
2. Paste `https://mcp.yamy.ai/guest` and select **Continue**. Claude may fill in **Yamy MCP**. Set the name to **Yamy** and check that **No sign-in** is detected.
3. Select **Add**. Once Claude shows **Connected**, start a new chat and [try a menu](#try-a-menu). Review each request. **Allow once** lets you try a lookup without granting ongoing permission.

[Claude custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## Grok Bot

In the desktop app, open **Connect apps** → **Add a custom connector**. Name it **Yamy**, select **Remote HTTPS** and paste the [server URL](#connection-settings). Leave headers and OAuth fields empty. Choose **Add plugin**. Check that Yamy appears in the connected tools before you [try a menu](#try-a-menu).

Grok Bot supports interactive cards over a remote connection. A local command cannot display them. Custom connectors have no marketplace installation link, so add the URL directly. Opening a draft in Grok Bot does not install Yamy.

[Draft links and installation limits](https://docs.grok.com/grok-bot/deep-links) · [Grok Bot setup](https://docs.grok.com/grok-bot/computer-and-apps) · [MCP support](https://docs.grok.com/grok-bot/mcp)

## Meta Muse

[Meta's connector guide](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/) describes asking Muse to create a connector. Availability varies by account. To check, ask in a fresh chat.

> Can you connect directly to Yamy's read-only remote MCP server at https://mcp.yamy.ai/guest using Streamable HTTP without authentication? Only add it if you support that connection directly. Don't create a wrapper, run code or request credentials.

Check **Settings → Connectors** for Yamy, then [try a menu](#try-a-menu) in a new conversation. Muse controls how it displays suggestions.

## Instinct

If [Instinct](https://instinct.com/) offers a remote connector, use the [connection settings](#connection-settings) and review its permissions. You can ask in Messages.

> Can you connect to Yamy at https://mcp.yamy.ai/guest using Streamable HTTP without sign-in? If you can’t connect directly, let me know.

A preview link doesn’t confirm a saved connection. Check the restaurant and menu prices before relying on a preview.

## Codex

Use the [Codex plugin CLI](https://developers.openai.com/codex/plugins) to install from this repository.

```sh
codex plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
codex plugin add yamy@yamy
codex plugin list
```

Start a new session, confirm Yamy appears in the connected tools and [try a menu](#try-a-menu). This package includes three dining skills: `choose-what-to-order`, `plan-my-meal`, and `check-dietary-fit`. Codex decides when to load them. An installed skill does not guarantee a visual response.

<details>
<summary>Claude Code CLI</summary>

For the Claude chat app use the [Claude connector instructions](#claude) above. For Claude Code, run these commands.

```sh
claude plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
claude plugin install yamy@yamy
claude plugin list
```

Start a new Claude Code session and confirm the plugin and its three dining skills are available. Claude decides when to load a skill. The Claude chat custom connector above connects the menu service separately. Pasting its URL does not install these files.

</details>

## Support

**Yamy is missing from chat.** Follow the [setup for your agent](#choose-your-agent) in the workspace where you plan to chat. In ChatGPT, a plugin marked **Desktop only** won't appear in web chats. If you already have a web connection, refresh it and start a fresh chat.

**You see text, missing photos or fewer tools.** [Check the connection](#check-the-connection) and [try the sample request](#try-a-menu). A particular dish may lack a photo. Check the dish detail in the actual menu. An agent that only displays text can't show interactive cards.

**The restaurant or price looks wrong.** Check the name and address before choosing a dish. Open the restaurant's own Yamy menu link if you have it. Some locations and specials may be unavailable. Confirm current prices with the restaurant. Yamy helps you decide and can't place an order or edit a menu.

To disconnect, remove Yamy in your agent's plugin or connector settings. The public menu never needs a password.

For help, email [support@yamy.ai](mailto:support@yamy.ai) with the public restaurant name and location, your agent and what went wrong. Leave out private chats, health details, saved preferences and credentials.

[Privacy](https://yamy.ai/privacy) · [License](LICENSE)
