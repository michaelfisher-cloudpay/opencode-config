# 🚀 OpenCode Configuration

My personal OpenCode AI configuration with multi-provider support, MCP servers, and custom skills.

![OpenCode](https://img.shields.io/badge/OpenCode-AI%20Coding-blue?style=for-the-badge&logo=ai)
![Models](https://img.shields.io/badge/8+-Models-green?style=for-the-badge)
![Security](https://img.shields.io/badge/Gitleaks-Scanning-red?style=for-the-badge)

---

## ✨ Features

### 🔐 Multi-Provider Authentication

| Provider | Models | Auth |
|----------|--------|------|
| **OpenAI (Codex)** | GPT series | OAuth |
| **Z.AI** | GLM (Coding Plan) | API Key |
| **Minimax** | Via OpenRouter BYOD | API Key |

### 🤖 Available Models

#### OpenAI (Codex OAuth)
```
🎯 GPT 5.2 Series
├── gpt-5.2-none/medium/high/xhigh    (272K ctx / 128K out)
├── gpt-5.2-codex-low/medium/high     (272K ctx / 128K out)
└── Reasoning effort: none → xhigh
```

#### Coding Plans (Z.AI + OpenRouter)

| Provider | Plan | Route | Notes |
|----------|------|-------|-------|
| **Z.AI** | GLM Coding Plan | Direct API | OpenRouter BYOK charges API cost, not coding plan |
| **OpenRouter** | Minimax BYOK | Via OpenRouter | Uses Minimax coding plan API key |

> **Why Mixed Setup?** We use OpenRouter BYOK to save on provider setup, allowing both Minimax and GLM through one provider. However, Z.AI's OpenRouter BYOK endpoint points to their API billing (not coding plan), so we use Z.AI directly for GLM models and Minimax via OpenRouter BYOK.

### 🔧 MCP Servers

| Server | Type | Purpose |
|--------|------|---------|
| **Context7** | Remote | Documentation search for any library/framework |
| **Chrome DevTools** | Local | Browser automation with Chromium |

### 🧠 Skills

| Skill | Purpose |
|-------|---------|
| **github** | GitHub workflow best practices using `gh` CLI |
| **kernel** | Remote browser automation using the Kernel CLI |
| [**cloudpay-repo-migration**](skills/cloudpay-repo-migration/SKILL.md) | Choose among the six Bitbucket-to-GitHub workflows and verify current upstream behavior and inputs. |
| [**cloudpay-terraform-cutover**](skills/cloudpay-terraform-cutover/SKILL.md) | Run the 12 Terraform cutover checkpoints, from preflight to Jira closeout. |
| [**cloudpay-jira-migration-closeout**](skills/cloudpay-jira-migration-closeout/SKILL.md) | Post verified cutover evidence and close the Migrate and Validate tickets. |

For CloudPay migrations, start with `@cloudpay-repo-migration` or the [Terraform operator guide](cloudpay-terraform-cutover-guide.md). The migration repo's current workflow and implementation determine the inputs and behavior for each run.

---

## 📁 Structure

```
~/.config/opencode/
├── opencode.jsonc          # V2 server configuration
├── cli.json                # Global terminal settings and keybinds
├── agents/                 # Custom agents (native V2 frontmatter)
├── command/                # Slash commands (V2 also supports this legacy directory)
├── AGENTS.md               # Agent instructions
├── skill/
│   └── github/            # GitHub workflow skill
├── tool/
├── .github/
│   └── workflows/
│       └── gitleaks.yml   # Secret scanning
└── providers/             # Provider configs
```

---

## 🔒 Security

### Gitleaks Secret Scanning

This repo includes a GitHub Actions workflow that:

- ✅ Scans every push/PR for secrets
- ✅ Detects API keys, tokens, passwords
- ✅ Blocks commits with exposed secrets
- ✅ Creates security issues when found

---

## 🚀 Quick Start

### 1. Install OpenCode

```bash
# Using Bun (recommended)
bun install -g --trust @opencode/cli
```

### 2. Clone This Config

```bash
git clone https://github.com/MichaelFisher1997/opencode-config.git ~/.config/opencode
```

### 3. Authenticate

```bash
# OpenAI (Codex) - OAuth
opencode auth login

# ZhiPuAI - API Key
export ZHIPUAI_API_KEY="your-key"
```

### 4. Start Coding

```bash
opencode
```

---

## 💡 Usage Examples

### Use Specific Models

```bash
# Codex for coding tasks
opencode --model openai/gpt-5.2-codex-high "Write unit tests"
```

### Browser Automation

```bash
# OpenCode with Chrome DevTools
# MCP server automatically enabled for browser tasks
```

---

## ⚙️ Configuration

### Models

Configure models in `opencode.jsonc`.

### MCP Servers

```jsonc
{
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp"
      }
    }
  }
}
```

---

## 🔧 Troubleshooting

### Authentication Issues

```bash
# Re-authenticate
opencode auth logout
opencode auth login

# Check credentials
opencode auth list
```

### Model Not Found

- Verify model name in `opencode.jsonc`
- Check plugin is loaded: `opencode models`
- Ensure authentication is complete

### Stale Model/Provider State

If OpenCode keeps using old provider or model selections after config changes, clear the desktop state cache under `~/.local/share/ai.opencode.desktop/` and restart OpenCode.

### Snapshots

Snapshots are enabled in `opencode.jsonc` with `"snapshots": true` for filesystem undo and revert behavior.

### OpenCode V2

This configuration uses native V2 fields: `agents`, `permissions`, `plugins`, `mcp.servers`, `update`, and `experimental.policies`. Agent variants are appended to model references with `#`.

Terminal settings live in `cli.json`, including Ctrl+Tab variant cycling and the built-in TPS display. The retained `tui.json` files are V1 settings and are ignored by V2 once `cli.json` exists.

The Codex identity plugin lives in `plugins/codex-identity/` and uses `@opencode/plugin` and the V2 `model.request` hook. Install its dependency with `bun install` from that directory. Keep local `service.json` settings out of Git because they contain the background service password.

Global instructions live in `AGENTS.md`; V2 does not currently load the additional files listed in `instructions`. Quit and restart OpenCode after migration. If a shared V2 service is already running, use `opencode service restart` to activate updated server configuration.

### MCP Server Issues

```bash
# Check MCP status
opencode mcp list

# Restart MCP servers
opencode mcp restart
```

---

## 📚 Resources

- [OpenCode V2 Docs](https://opencode.ai/v2/docs/)
- [V1 to V2 Migration](https://opencode.ai/v2/docs/migrate-v1)
- [Context7 MCP](https://mcp.context7.com/)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [Codex Auth](https://github.com/numman-ali/opencode-openai-codex-auth)

---

## 🤝 Contributing

This is a personal configuration, but feel free to:

- Fork and adapt for your needs
- Suggest improvements via issues
- Share your own OpenCode configs

---

## 📝 License

The PR review and delivery workflows adapt [TStack at 1b7c50e](https://github.com/t3dotgg/tstack/tree/1b7c50ecfdd85154180fa0282a75a7f635ea451e) ([MIT license](LICENSE.tstack)).

This configuration is personal and not licensed for distribution.

OpenCode and related projects have their own licenses.

---

<div align="center">

**Built with ❤️ using OpenCode**

[Star](https://github.com/MichaelFisher1997/opencode-config) • [Issues](https://github.com/MichaelFisher1997/opencode-config/issues)

</div>
