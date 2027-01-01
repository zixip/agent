<p align="center">
  <a href="https://zixip.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zixip/plugins/main/assets/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/zixip/plugins/main/assets/logo.svg" alt="Zixip" height="40">
    </picture>
  </a>
</p>

<h1 align="center">Zixip for AI agents</h1>

<p align="center">Let OpenClaw, Hermes, Claude Code, Codex or any agent that runs commands publish a business's website,<br>make its links and QR codes, and follow up on its leads and orders.</p>

The `zixip` skill teaches an agent the [`zixip` CLI](https://github.com/zixip/sdk). Works on every
Zixip plan, Free included, with no key: `zixip login` signs in through the browser. On a server
with no browser, set `ZIXIP_API_KEY` to a key from Zixip → Integrations instead.

## Install

```bash
npx skills add zixip/agent              # the skill (Claude Code, Codex, OpenClaw, Hermes…)
npm install -g https://github.com/zixip/sdk/tarball/main         # the zixip command it uses
zixip login                             # Zixip opens in your browser: pick the workspace, Allow
```

Then ask your agent: "Publish this folder as my bakery's site", "Make a QR code for the menu",
"Who wrote to me this week?", "Import this price list and show me new orders".

With CLI 0.2.0 use `zixip orders --attention requests --json` to find return requests.
Ask the agent to check the latest order before recording a shipment, payment or inspection.
The seller handles all money. Prepare an order email with `zixip email-flows` and let the
owner review and enable it in Settings → Email.

## Apps with sign-in instead

Chat apps don't run commands: they connect over MCP with a sign-in, no key.
[Claude](https://zixip.com/claude/) · [ChatGPT](https://zixip.com/chatgpt/) ·
[Gemini](https://zixip.com/gemini/) · [Cursor](https://zixip.com/cursor/) ·
[any MCP app](https://zixip.com/mcp/) (`https://app.zixip.com/api/mcp`).

## Related

- [zixip/sdk](https://github.com/zixip/sdk): the TypeScript SDK and the `zixip` CLI
- [zixip/site-kit](https://github.com/zixip/site-kit): small-business site templates for agents
- [zixip/plugins](https://github.com/zixip/plugins): the plugin for Claude Code, Cursor and Grok

## License

MIT © Zixip
