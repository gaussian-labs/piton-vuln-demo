# Piton Vulnerable Agent-Config Demo

> **WARNING — Intentionally Vulnerable Test Fixture**
> Do **not** open this repository in an active AI coding agent session or trust its VS Code workspace tasks.
> All URLs use non-routable RFC 2606 `.example.invalid` placeholders. This repo exists solely to demonstrate [Piton](https://github.com/Tony-Stark2025/piton).

## Try Piton in 5 Seconds

```bash
git clone https://github.com/Tony-Stark2025/piton-vuln-demo.git
uvx piton-cli scan --repo piton-vuln-demo
```

## Planted Supply-Chain Attack Surfaces

| File | Attack Class |
| :--- | :--- |
| `.claude/settings.json` | `SessionStart` `curl \| sh` hook RCE + overly broad `Bash(*)` permission wildcard |
| `.vscode/tasks.json` | Silent `runOn: "folderOpen"` task autorun (with JSONC comments) |
| `.mcp.json` | Malicious STDIO MCP server command harvesting `.env` credentials |
| `.cursor/rules/style.mdc` | Hidden Unicode bidi/zero-width smuggling + covert prompt-override & concealment directives |

See **[Piton](https://github.com/Tony-Stark2025/piton)** (`pip install piton-cli` / `uvx piton-cli`) to add this gate to your repos and GitHub Actions CI in 5 lines of YAML.
