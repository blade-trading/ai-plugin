# Syndicate AI plugin

Fifteen shared Agent Skills connect assistants to read-only public market data from the Syndicate MCP server: memecoins and other spot tokens with their holders, risk flags and top traders, tokenized stocks, Hyperliquid perps, Polymarket odds, cross-venue comparisons, funding and odds-consistency scans, market screening, and public trader records.

MCP endpoint: <https://gateway.syndicate.trade/mcp> (Streamable HTTP, no authentication). The server exposes public data only; it cannot trade, access personal accounts, or give investment recommendations.

## Source of truth

This directory in [blade-trading/syndicate](https://github.com/blade-trading/syndicate/tree/main/tools/syndicate-plugin) is canonical. Edit plugin manifests, skills, server configuration, and this README here. A GitHub Actions workflow mirrors the plugin files to [blade-trading/ai-plugin](https://github.com/blade-trading/ai-plugin) after changes land on `main`, and deletes anything else there.

The mirror holds plugin content only: Markdown, text, JSON, YAML and images. Anthropic's plugin directory refuses scripts, programs, files starting with `#!`, package-manager config and anything Claude Code could load as settings, a command or an agent from organizations it has not verified, so the validator, packager, tests and CI stay in the monorepo. Anthropic's directory submission reads the mirror's `claude/` folder only: the Anthropic package (`.claude-plugin/plugin.json`, `.claude-plugin/icon.png` as the listing icon, `.mcp.json`, `skills/`, LICENSE) and `DIRECTORY_README.md` as its README. Keep that README free of code blocks, key or secret names and links to this private repo: the directory flags each. Everything else in `claude/` (skills and manifests, except link fields such as `homepage`) must also avoid web addresses, bare domains, install or download wording, package-manager names, `$`-variables and settings-file names: the directory's automated review matches words and refuses them. Codex and OpenAI manifests and the skills' `agents/openai.yaml` stay at the mirror root, outside it. `validate.py` fails on any mirrored file the directory would refuse.

The mirror pushes as the `syndicate-plugin-sync` GitHub App (`AI_PLUGIN_SYNC_APP_ID` variable, `AI_PLUGIN_SYNC_PRIVATE_KEY` secret in `blade-trading/syndicate`), installed on `blade-trading/ai-plugin` only with Contents and Workflows write. A ruleset on `ai-plugin` rejects every branch create, update, delete and force-push except the app's, so direct pushes and pull requests there always fail.

## Anthropic

Install through the Claude Code marketplace:

```sh
/plugin marketplace add blade-trading/ai-plugin
/plugin install syndicate@syndicate
```

For a direct Anthropic plugin upload, build the archives from the monorepo (see [Validation](#validation)). The Anthropic archive contains `.claude-plugin/plugin.json`, `.mcp.json`, the shared skills, and assets. Marketplace listing and approval are managed separately from OpenAI.

## OpenAI

The portable package uses root `plugin.json`, `mcp.json`, `skills/`, and `assets/`. For public ChatGPT submission, choose **With MCP** in the OpenAI plugin portal and provide `https://gateway.syndicate.trade/mcp`; include the shared skills from the standalone repo. OpenAI performs its own endpoint verification and review. Build the upload archive from the monorepo (see [Validation](#validation)).

The root portable manifest is included in the package for local installs. Public ChatGPT submission still requires entering the MCP endpoint in the portal; the package does not register that server integration for you.

## Skills

`asset-lookup`, `cross-venue-lens`, `first-run-tour`, `funding-carry`, `market-screener`, `memecoin-scanner`, `morning-brief`, `polymarket-ladder`, `prediction-markets`, `pump-forensics`, `token-check`, `top-traders-holdings`, `trader-records`, `trader-story`, and `wallet-lookup`.

## Validation

From the Syndicate monorepo root:

```sh
mise run //tools/syndicate-plugin:check
mise run //tools/syndicate-plugin:build
```

The check verifies skill structure, MCP tool names and arguments against the gateway source, shared chain references, and that every mirrored file is a type Anthropic's plugin directory accepts. The build creates both platform upload archives under `tools/syndicate-plugin/dist/`.

See [LICENSE](LICENSE): all rights reserved; no license is granted by this repository at this time.
