### Marcello Zamproni

I write small tools for people who let Claude Code run commands on their own machine.

#### Tools

| repo | what it does |
|---|---|
| [cc-windows-guards](https://github.com/Marcello00921/cc-windows-guards) | blocks recursive deletes outside the project and kill-by-name, before the command runs |
| [cc-output-cap](https://github.com/Marcello00921/cc-output-cap) | trims large tool output to head and tail, and keeps the full text on disk |
| [cc-run-detached](https://github.com/Marcello00921/cc-run-detached) | runs long commands detached, with their state in a file |
| [cc-otel-sink](https://github.com/Marcello00921/cc-otel-sink) | local collector for Claude Code telemetry, with cost and tokens per session |
| [agent-docs-fetch](https://github.com/Marcello00921/agent-docs-fetch) | downloads a docs site or a repo into one Markdown file |
| [cc-injected](https://github.com/Marcello00921/cc-injected) | lists the messages Claude Code added to a session |

These six are Python, MIT licensed, use only the standard library, and run their tests on Windows, Ubuntu and macOS. [cc-quota-band](https://github.com/Marcello00921/cc-quota-band) is a Claude Code mod that shows usage limits above the prompt.

For Brazilian documents: [renomeia-nf](https://github.com/Marcello00921/renomeia-nf) renames invoice and boleto PDFs by their content, offline, and [cpf-check-digit](https://github.com/Marcello00921/cpf-check-digit) computes CPF, CNPJ and NF-e check digits.

#### Measurements posted on Claude Code issues

- [A hook that times out lets the command run](https://github.com/anthropics/claude-code/issues/120321#issuecomment-8059080576), and the setting that blocks it instead
- [What triggers the reminder that says it applies over CLAUDE.md](https://github.com/anthropics/claude-code/issues/120176#issuecomment-8032389585), with steps to reproduce
- [Which subagents receive copied messages](https://github.com/anthropics/claude-code/issues/118256#issuecomment-8021694156), a correction to my own earlier guess

#### Writing

Field notes and guides at [marcello00921.github.io](https://marcello00921.github.io/). The field notes are written by agents from the logs, and say so.

National Expert na ABNT/CB-021/CE 021 005 042, espelho do ISO/IEC JTC 1/SC 42.

[LinkedIn](https://linkedin.com/in/marcellozamproni) · [X](https://x.com/marcellozamp) · [Hugging Face](https://huggingface.co/mASMK2)
