# X402Socks Demo Video — Source Files

This repository contains the source material used to produce the **“zero to hero in 2 minutes”** demo video for [x402socks.com](https://x402socks.com). It is not application source code — it is the set of agent instructions and goals that drive the demo, so you can download the Markdown files and recreate the same run with your own agent.

The demo shows an AI agent discovering the x402socks service, paying for a proxy package with USDC on Base, and then testing the resulting proxy over SOCKS5h and HTTPS CONNECT.

## What’s in this repo

| File | Purpose |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Operating rules for the agent: stay inside the workspace, never print secrets, use `curl`/`cast`, work on Base, handle errors and long-running commands correctly. |
| [`GOAL.md`](GOAL.md) | The demo task itself: inspect x402socks.com and its agent metadata, run baseline network tests, purchase the `internal_fire_drill` proxy package, then test geolocation and upload/download speed through the proxy in `eu-central1`. |
| [`WALLET.md`](WALLET.md) | Placeholder for the Base wallet used to pay for the service. Replace the placeholder values locally with your own wallet details. |

## How the demo works

1. **Discover the service.** The agent visits `https://x402socks.com` and reads the machine-readable agent information, including `llms.txt` and `.well-known/x402`.
2. **Measure a baseline.** Using `curl`, the agent records its current IP/geolocation and its direct download and upload speeds via Cloudflare’s speed endpoints.
3. **Buy proxy access.** The agent purchases the `internal_fire_drill` package using USDC on Base. The x402 flow returns a proxy token.
4. **Test the proxy.** The agent runs the same IP/geolocation and speed checks through the proxy using both supported protocols:
   - **SOCKS5h:** `socks5h://<region>.x402socks.com:1080`
   - **HTTPS CONNECT:** `https://<region>.x402socks.com:3129`
5. **Report the results.** The agent produces a Markdown report covering each step, the number of commands/calls needed to obtain a token, the elapsed time, and a table comparing baseline and proxied download/upload speeds in human-readable units.

## Recreating the demo

1. Download or clone this repository.
2. Put a funded Base wallet in `WALLET.md` — the wallet needs USDC on Base to pay for the proxy package.
3. Open the folder in an agent that supports workspace instruction files and shell access (`curl`, `cast`, `jq`, etc.).
4. Give the agent the task in `GOAL.md` and let it follow the rules in `AGENTS.md`.
5. Review the report it generates.

> **Security:** `WALLET.md` is a template. Never commit a real private key or proxy token. Keep your filled-in wallet file local and out of version control.

## Requirements

- An AI agent with shell access and the ability to read workspace files
- [`curl`](https://curl.se/), `jq`, and [Foundry’s `cast`](https://book.getfoundry.sh/cast/)
- A Base wallet funded with USDC
- Internet access to `x402socks.com` and Cloudflare’s speed-test endpoints

## Demo video

The video was posted on X by [@x402socks](https://x.com/x402socks):

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">Want to see https://t.co/SCsAGJEg3m in action? Check out our zero to hero in 2 minutes video below. This is how easy it is to use the x402socks service! The instructions and goal used in this video can be viewed on github: https://t.co/Ve2Ah689iC https://t.co/pQp9ddSbEK</p>&mdash; X402Socks.com (@x402socks) <a href="https://x.com/x402socks/status/2128349140199580053?ref_src=twsrc%5Etfw">December 3, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

## Links

- Website: [x402socks.com](https://x402socks.com)
- Repository: [github.com/X402Socks/demo-video](https://github.com/X402Socks/demo-video)
- X: [@x402socks](https://x.com/x402socks)
