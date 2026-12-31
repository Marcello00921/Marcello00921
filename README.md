### Marcello Zamproni

**I automate real work with AI agents, and I try to make them good enough to run around the clock with less and less help from me, learning from their own mistakes.**

Automatizo processos com agentes de IA e tento deixá-los cada vez mais inteligentes, para rodarem 24 horas precisando cada vez menos de mim e aprendendo com os próprios erros. National Expert na ABNT/CB-021/CE 021 005 042, espelho do ISO/IEC JTC 1/SC 42.

#### How it is going, in public

- **[Would you have caught me?](https://marcellozamproni.com/would-you-have-caught-me/?o=gh)** Six real statements my AI made in one day of work. Some were wrong. You decide which ones you would have checked.
- **[Every agent call, drawn hour by hour](https://marcellozamproni.com/)**, including the ones that did not finish and the ones that were refused.
- **[One hour of cache, two opposite answers](https://marcellozamproni.com/essays/one-hour-cache-for-subagents/)**: the same Claude Code setting would have cut cache costs by 23% for one group of my subagents and raised them by 32% for another.
- **[Two broken links in the llms.txt of OpenAI's Agents SDK](https://github.com/openai/openai-agents-python/issues/7029)**: I reported them, and a maintainer [fixed them the same day](https://github.com/openai/openai-agents-python/pull/7031).
- **[A Claude Code hook that times out lets the command run](https://github.com/anthropics/claude-code/issues/120321#issuecomment-8059080576)**: measured, with the setting that blocks it instead.

#### Fixes accepted by other projects

- **[docx](https://github.com/dolanmiu/docx/pull/4187)**: list numbers such as 1.1, (a) and Art. 1º, in a web page saved from Word, turned into bullets. The maintainer corrected three cases my patch got wrong. Out in 9.24.0.
- **[planning-with-files](https://github.com/OthmanAdi/planning-with-files/pull/443)**: a plan named "Relatório de Inspeção" became `relat-rio-de-inspe-o`. Now it is `relatorio-de-inspecao`. The maintainer added Vietnamese letters, a PowerShell fallback and protection for names that collide. Out in v3.37.4.
- **[unstructured](https://github.com/Unstructured-IO/unstructured/pull/5096)**: the title of a form section came out glued to the next words, as in "Shipping addressStreet and number". The maintainer's review found two things my first version broke, and I fixed both before the merge.
- **[go-pix](https://github.com/fonini/go-pix/pull/19)**: a long key plus a long description gave a broken Pix code and no error. Now it returns an error. Out in v1.1.3.
- **[duckdb-web](https://github.com/duckdb/duckdb-web/pull/8101)**: five of the 17 links in DuckDB's llms.txt returned 404.

They were written with Claude, and each pull request says so.

#### Tools that came out of it

| when agents run on their own | tool |
|---|---|
| the context grows and you want to know why | [cc-output-cap](https://github.com/Marcello00921/cc-output-cap) |
| a long job gets cut off, or nobody remembers it is running | [cc-run-detached](https://github.com/Marcello00921/cc-run-detached) |
| a command is about to delete or kill the wrong thing | [cc-windows-guards](https://github.com/Marcello00921/cc-windows-guards) |
| you want cost and tokens per session, on your machine | [cc-otel-sink](https://github.com/Marcello00921/cc-otel-sink) |
| the session contains instructions you did not write | [cc-injected](https://github.com/Marcello00921/cc-injected) |

Also: [agent-docs-fetch](https://github.com/Marcello00921/agent-docs-fetch), [cc-quota-band](https://github.com/Marcello00921/cc-quota-band), [padroes-de-agentes](https://github.com/Marcello00921/padroes-de-agentes), [renomeia-nf](https://github.com/Marcello00921/renomeia-nf), [cpf-check-digit](https://github.com/Marcello00921/cpf-check-digit), [cnab240-split-payment-samples](https://github.com/Marcello00921/cnab240-split-payment-samples).

More at [marcellozamproni.com](https://marcellozamproni.com/). Agents write the field notes there from the logs, and the notes say so.

[LinkedIn](https://linkedin.com/in/marcellozamproni) · [X](https://x.com/marcellozamp) · [Hugging Face](https://huggingface.co/mASMK2)
