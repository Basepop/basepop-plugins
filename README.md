# Basepop plugins

The Basepop plugin for AI apps: Basepop's connector, which reads a business's Shopify, Meta Ads and Google Ads numbers from Basepop, and skills that teach the AI how to work with them. You need a Basepop account: see https://basepop.app.

## Adding it

Add this repository, `Basepop/basepop-plugins`, as a plugin marketplace in your AI app, then install the `basepop` plugin from it.

- Claude Code: `/plugin marketplace add Basepop/basepop-plugins`, then `/plugin install basepop@basepop`.
- Codex: `codex plugin marketplace add Basepop/basepop-plugins`, then `codex plugin add basepop@basepop`.

Installing it asks you to sign in to Basepop. What the skills do is in [the plugin's README](plugins/basepop/README.md).

## What's here

- `plugins/basepop/`: the plugin in Claude's format (`.claude-plugin/plugin.json`, `.mcp.json`).
- `agent-plugins/basepop/`: the same plugin, with the same skills, in the portable Agent Plugins format that ChatGPT and Codex read (`plugin.json`, `mcp.json`).
- `.claude-plugin/marketplace.json`: the marketplace as Claude reads it.
- `.agents/plugins/marketplace.json`: the marketplace as ChatGPT and Codex read it.

An installed copy updates when the plugin's version changes.

## Support

Email hello@basepop.app or see https://basepop.app/contact.

This repository is published automatically from Basepop's own repository. Nobody edits it by hand, and a change made here is overwritten the next time Basepop publishes it.
