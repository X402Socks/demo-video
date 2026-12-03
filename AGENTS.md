## Hard boundary: stay inside the current working directory, do not leak secrets

**Commands.** Prefer native shell commands like curl, cast and use here-file notation to write the report in markdown format over writing scripts in python.
**Web3 Wallet.** You have a wallet to pay for services with USDC on BASE in `WALLET.md`, never expose the private key in chat or logs. Use `cast` locally to generate transactions and signatures. Work exclusively on the base network, use free base RPC such as https://rpc.nodeflare.app/base/public or any other free RPCs to submit your executions or validate balances and addresses.
**Working directory.** Every path stays inside this workspace. Create scratch files under `./tmp/` (or another directory inside the workspace), never under `/tmp` or any parent/sibling directory. Do not `cd` outside the workspace. Absolute paths must be trimmed to obey this rule. 
**Never print secrets.** Private keys and proxy tokens must not appear in output, logs, URLs, or commits. Read them by path only.
**Non-empty command arrays.** `run_commands` requires a non-empty `commands` array of complete shell strings. Never emit an empty array or fragments of a command split across multiple calls.
**One command per array element.** Keep multi-line scripts, loops, and heredocs as a single string in one array element. Do not split one logical command across turns.
**Stop on error.** If a tool call is rejected or fails, do not retry the identical call. Read the error, change the approach, and try something different.
**Validate syntax first.** Before a long/complex shell command, run a short syntax check or a minimal version locally.
**Background long tasks.** For commands that may exceed ~30s (sleeps, probing, downloads), use `start_background_command` and poll with `get_background_command` instead of blocking `run_commands`.
**Poll files, not re-runs.** Read persisted output (`probes.jsonl`, logs, result files) instead of re-invoking the same command.
