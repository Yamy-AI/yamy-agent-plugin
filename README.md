# Yamy

Connect your agent to Yamy’s read-only restaurant menu service. Choose one installation method.

## Remote MCP

In an agent that supports remote MCP servers, add **Yamy** with Streamable HTTP and no authentication.

```text
https://yamy-agent-mcp.vercel.app/api/mcp
```

[ChatGPT web setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [Claude setup](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

## Codex

```sh
codex plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
codex plugin add yamy@yamy
codex plugin list
```

## Claude Code

```sh
claude plugin marketplace add https://github.com/Yamy-AI/yamy-agent-plugin.git
claude plugin install yamy@yamy
claude plugin list
```

Start a new session and confirm that Yamy appears in the connected tools. No API key or local server is required.

[Privacy](https://yamy.ai/privacy) · [License](LICENSE)
