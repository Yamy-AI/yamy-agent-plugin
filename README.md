# Yamy Agent Plugin

A Yamy plugin that brings restaurant menus to AI agents. It connects the guest's agent to Yamy's read-only MCP for restaurant lookup, dish recommendations, pairings, and follow-up courses. Hosts that support MCP Apps can display the interactive Yamy card in the conversation.

## Claude Code

Add this GitHub repository as a plugin source and install Yamy:

```text
/plugin marketplace add Yamy-AI/yamy-agent-plugin
/plugin install yamy@yamy
```

The package includes Yamy's presentation skill and configures its remote MCP. Approve the connection if the host prompts you.

## Claude connectors

For a Claude surface that supports custom remote connectors, connect the [Yamy MCP URL](https://yamy-agent-mcp-teamyamy.vercel.app/api/mcp) in the host's connector settings if it requires manual approval. The server sends the recommendation instructions during initialization and serves the card resource. The host controls plugin setup and the rendering of interactive cards.

## Pilot

Open the [Maison des Princes handoff](https://yamy-agent-mcp-teamyamy.vercel.app/maison), copy the prepared prompt, then open your agent and paste it. Use the exact restaurant ID `maison_des_princes`. This pilot serves Maison des Princes.

## License

The files in this repository are licensed under [MIT](LICENSE).
