<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme-banner-night.png" />
    <img src="./assets/readme-banner-day.png" alt="herogpu docs (formerly ZeroGPU)" width="100%" />
  </picture>
  <div style="display: flex; justify-content: center; gap: 0.5em; flex-wrap: wrap;">
    <a href="https://herogpu.com/"><strong>Website</strong></a>
    <span>•</span>
    <a href="https://docs.herogpu.com"><strong>Documentation</strong></a>
    <span>•</span>
    <a href="https://github.com/zerogpu"><strong>GitHub</strong></a>
  </div>
</div>

<br/>

This is the **official documentation** repository for [herogpu](https://herogpu.com/) (formerly ZeroGPU). It contains the API reference, platform guides, cookbook recipes, and SDK examples. The docs are hosted at [docs.herogpu.com](https://docs.herogpu.com).

## Table of contents

- [Connect herogpu docs to AI tools](#connect-herogpu-docs-to-ai-tools)
  - [What is MCP?](#what-is-mcp)
  - [Connect to Claude Code](#connect-to-claude-code)
  - [Connect to Cursor](#connect-to-cursor)
- [Contributing](#contributing)
  - [Run locally](#run-locally)
  - [Submitting changes](#submitting-changes)
- [License](#license)

---

## Connect herogpu docs to AI tools

### What is MCP?

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io) lets AI applications connect to external data sources in a standard way. Connecting your AI coding tool to herogpu docs via MCP gives it live search over the full documentation. Updates to the docs are reflected automatically.

Herogpu docs hosts an MCP server at:

```
https://docs.herogpu.com/mcp
```

### Connect to Claude Code

**Step 1:** Add the MCP server:

```bash
claude mcp add --transport http herogpu-docs https://docs.herogpu.com/mcp
```

**Step 2:** Verify: run `claude mcp list` and confirm `herogpu-docs` appears. In a Claude Code session, ask a question about herogpu; answers will be grounded in the docs.

### Connect to Cursor

**Step 1:** Open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`) → **Open MCP settings**.

**Step 2:** Click **Add custom MCP** and add:

```json
{
  "mcpServers": {
    "herogpu-docs": {
      "url": "https://docs.herogpu.com/mcp"
    }
  }
}
```

Save, restart Cursor, then ask a question about herogpu in chat to verify.

---

## Contributing

### Run locally

Prerequisites: Node.js.

```bash
npm i -g mint
cd docs
mint dev
```

Preview at `http://localhost:3000` (or the port Mintlify reports).

**API playground:** Each **model** has a live playground under **API Reference → Endpoints → By model** (and on its catalog page). Specs live in `api-reference/openapi/playgrounds/*.openapi.json` and the `docs.json` nav is maintained by hand. These files are committed and edited directly, there is no longer a generator.

**Batch & Files playgrounds** use `api-reference/openapi/batch.openapi.json` (hand-maintained; all `/v1/files` and `/v1/batches` paths). Playground pages live flat under `api-reference/`: `upload-file.mdx`, `list-files.mdx`, `retrieve-file.mdx`, `download-file.mdx`, `delete-file.mdx`, `create-batch.mdx`, `retrieve-batch.mdx`, `list-batches.mdx`, `cancel-batch.mdx`. These are also hand-maintained.

Docs use ASCII hyphens only (no em/en dashes). Check this by hand when editing prose.

**Integrations and cookbooks:** an integration's guide lives at `integrations/<slug>.mdx` (SDKs under `integrations/sdk/`). A cookbook built around one integration names it in its frontmatter, e.g. `integration: litellm`, and adds a `tag` with that integration's page title, e.g. `tag: "LiteLLM"`, which Mintlify shows as a badge next to the cookbook in the Cookbook sidebar; general cookbooks leave both out. Nick Fury, our GTM agent, reads both from `main` to track docs coverage of each integration, so a merged guide or cookbook shows up there without anyone linking it by hand.

See `api-reference/openapi/zerogpu.openapi.json` and `api` in `docs.json`. Validate with `mint validate`.

### Submitting changes

1. Edit `.mdx` or `.md` files in this repo.
2. Run `mint dev` to confirm the site builds.
3. Open a pull request with a clear description.

[Mintlify docs](https://mintlify.com/docs) for configuration and components.

---

## License

[LICENSE](./LICENSE)
