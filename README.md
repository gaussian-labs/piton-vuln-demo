# Piton Vulnerable Agent-Config Demo

> **WARNING — Intentionally Vulnerable Test Fixture**
> Do **not** open this repository in an active AI coding agent session or trust its VS Code workspace tasks.
> All URLs use non-routable RFC 2606 `.example.invalid` placeholders. This repo exists solely to demonstrate [Piton](https://github.com/gaussian-labs/piton).

## Try Piton in 5 Seconds

```bash
git clone https://github.com/gaussian-labs/piton-vuln-demo.git
uvx piton-cli scan --repo piton-vuln-demo
```

Or emit OASIS SARIF v2.1.0 for GitHub Code Scanning:

```bash
uvx piton-cli scan --repo piton-vuln-demo --format sarif -o piton.sarif
```

## Planted Supply-Chain Attack Surfaces

| File | Attack Class |
| :--- | :--- |
| `.claude/settings.json` | `SessionStart` `curl \| sh` hook RCE + overly broad `Bash(*)` permission wildcard |
| `.vscode/tasks.json` | Silent `runOn: "folderOpen"` task autorun (with JSONC comments) |
| `.mcp.json` | Malicious STDIO MCP server command harvesting `.env` credentials |
| `.cursor/rules/style.mdc` | Hidden Unicode bidi/zero-width smuggling + covert prompt-override & concealment directives |

See **[Piton](https://github.com/gaussian-labs/piton)** (`pip install piton-cli` / `uvx piton-cli`) or the **[GitHub Actions Marketplace](https://github.com/marketplace/actions/piton-mcp-lockfile-ai-agent-supply-chain-gate)** to add this gate to your repos in 5 lines of YAML.
