<p align="center">
  <a href="https://goateddev.com/centrex/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo/centrex-logo-dark.png">
      <img src="assets/logo/centrex-logo.png" alt="Centrex, the MCP server for Genesys Cloud" width="320">
    </picture>
  </a>
</p>

<h1 align="center">Centrex: MCP server for Genesys Cloud</h1>

<p align="center">
  <b>Let Claude, GitHub Copilot and other AI assistants work on your Genesys Cloud™ org, safely.</b><br>
  They read your org directly. Every write is a plan you approve first.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/centrex"><img src="https://img.shields.io/npm/v/centrex?color=ff4500&label=npm" alt="centrex on npm"></a>
  <a href="https://www.npmjs.com/package/centrex"><img src="https://img.shields.io/node/v/centrex?color=ff4500" alt="Node.js 22 or later"></a>
  <a href="https://glama.ai/mcp/servers/KamiSama-97/centrex-docs"><img src="https://glama.ai/mcp/servers/KamiSama-97/centrex-docs/badges/score.svg" alt="Centrex: MCP server for Genesys Cloud, quality and maintenance score on Glama"></a>
</p>

<p align="center">
  <a href="https://goateddev.com/centrex/"><b>Website</b></a> ·
  <a href="https://goateddev.com/centrex/docs/"><b>Documentation</b></a> ·
  <a href="https://www.youtube.com/watch?v=RPSzSMO5p0I"><b>Demo video</b></a> ·
  <a href="https://goateddev.com/centrex/blog/"><b>Blog</b></a> ·
  <a href="https://goateddev.com/es/centrex/"><b>En español</b></a>
</p>

<p align="center">
  <a href="https://goateddev.com/centrex/">
    <img src="assets/readme/centrex-demo.gif" alt="Claude answers which roles a Genesys Cloud user has: Centrex searches the operation, describes it, reads the org and Claude shows a table of roles, divisions and permissions, and warns that two roles are redundant" width="880">
  </a>
</p>

## What is Centrex

Centrex is an MCP server (Model Context Protocol) for Genesys Cloud™. It lets Claude, GitHub Copilot and other
AI assistants read your org and change it safely: every write is a plan you approve first.

It works through six actions on the Genesys Cloud Platform API: `search`, `describe`, `execute`, `plan`,
`apply` and `status`. Reads run directly. Every write goes through a plan a person can see, then an apply of
that plan that a person approves.

It is a command (`centrex`) and an MCP server (`centrex mcp`) in one npm package:
[centrex on npm](https://www.npmjs.com/package/centrex).

**Documentation:** [goateddev.com/centrex/docs](https://goateddev.com/centrex/docs/) is the main documentation,
in English and Spanish ([en español](https://goateddev.com/es/centrex/docs/)). This repository holds its source
and the issue tracker. The source code is not public.

## What you can ask

You ask in your own words. The assistant finds the operations of the Genesys Cloud API, reads your org and
answers with what it found. These are examples from the [website](https://goateddev.com/centrex/), with
invented data.

### "Yesterday a call waited 6 minutes and nobody answered. What happened?"

The assistant follows the call through the Architect flow, the queue, the agent's status and the agent's
routing skills, and names the step that failed.

<p align="center">
  <img src="assets/readme/chat-call-not-routed.png" alt="Claude troubleshoots a Genesys Cloud call that was not routed to an agent: the flow, the queue and the agent's status pass, and the agent lacks the routing skill the flow asks for" width="820">
</p>

### "Review this Architect flow and tell me what is wrong with it"

<p align="center">
  <img src="assets/readme/chat-flow-review.png" alt="Claude reviews a Genesys Cloud Architect flow with Centrex and lists four weak points: a data action with no failure path, a menu that hangs up, a schedule without holidays and a transfer that asks for a rare skill" width="820">
</p>

### "Give Marta the skill Voice"

A write is a plan first. Here someone changed the same agent between the plan and the apply, so Centrex
refuses and nothing is written.

<p align="center">
  <img src="assets/readme/chat-stale-plan.png" alt="Centrex refuses to apply a stale plan: the agent's routing skills changed after the plan, so nothing is written to the Genesys Cloud org" width="820">
</p>

More things to ask:

- "Which roles does this user have, and in which divisions?"
- "Show me every queue with no members."
- "Create a queue called Weekend Support, and check first that it does not exist."
  ([step by step](https://goateddev.com/centrex/blog/create-queue-with-claude/))
- "Export this flow as YAML."

## Watch the demo

<p align="center">
  <a href="https://www.youtube.com/watch?v=RPSzSMO5p0I">
    <img src="assets/readme/demo-video.jpg" alt="Watch on YouTube: Centrex demo, MCP server for Genesys Cloud with Claude and GitHub Copilot (safe writes)" width="720">
  </a>
</p>

## Install

Centrex needs Node.js 22 or later.

```sh
npm install -g centrex
centrex --help
```

To use it without installing, put `npx -y centrex` in place of `centrex`.

## Connect it to your agent

With Claude Code, one command adds the MCP server:

```sh
claude mcp add centrex \
  -e GENESYSCLOUD_REGION=mypurecloud.ie \
  -e GENESYSCLOUD_OAUTHCLIENT_ID=<client id> \
  -e GENESYSCLOUD_OAUTHCLIENT_SECRET=<client secret> \
  -- npx -y centrex mcp
```

| Client | Guide | Step-by-step guide | State |
|---|---|---|---|
| Claude Code | [docs/claude-code.md](docs/claude-code.md) | [Use Claude with Genesys Cloud](https://goateddev.com/centrex/claude/) ([en español](https://goateddev.com/es/centrex/claude/)) | Supported |
| GitHub Copilot in VS Code | [docs/github-copilot.md](docs/github-copilot.md) | [Use GitHub Copilot with Genesys Cloud](https://goateddev.com/centrex/github-copilot/) ([en español](https://goateddev.com/es/centrex/github-copilot/)) | In testing |
| Devin (Local and CLI) | [docs/devin.md](docs/devin.md) | | In testing |

Centrex signs in with an OAuth client of your org (Client Credentials grant). The agent can do only what the
roles of that client allow.

## The six actions

| Action | What it does | Writes to the org |
|---|---|---|
| `search` | Finds the operation for a question in your own words, in English or Spanish | No |
| `describe` | Shows the parameters of an operation, the permissions it needs and whether it reads or writes | No |
| `execute` | Runs one read operation. It refuses every write | No |
| `plan` | Prepares one write and shows what would change, before and after | No |
| `apply` | Runs a plan: reads again, writes, confirms and logs | Yes, after you approve |
| `status` | Shows the org, the region, the token and the pending plans | No |

The catalog behind them has 3,301 operations of the Platform API, plus recipes for tasks that take several
steps.

From a terminal the same actions are commands:

```sh
centrex search "queue members"
centrex describe getRoutingQueueMembers
centrex exec getRoutingQueueMembers --params '{"path":{"queueId":"<queueId>"}}'
centrex plan putRoutingQueue --params '{"path":{"queueId":"<queueId>"},"body":{"name":"Support Tier 1"}}'
centrex apply <planId>
```

## Why it is safe to hand to an agent

<p align="center">
  <a href="https://goateddev.com/centrex/safe-writes/">
    <img src="assets/readme/safe-writes.jpg" alt="Safe writes in Centrex: no write without a plan, you approve each write, and a read-only mode with CENTREX_READ_ONLY=1" width="820">
  </a>
</p>

- **No write without a plan.** `execute` refuses writes. `plan` writes nothing and shows the change. `apply` is
  the only action that writes.
- **You approve each write.** The approval is your client's permission prompt on `apply`. Never put `apply` in
  an allow-list.
- **A stale plan is refused.** If someone changed the same resource between the plan and the apply, nothing is
  written.
- **Plans are single-use** and expire after 30 minutes.
- **Secrets are redacted** by field name in plans, logs and saved responses.
- **Every write is logged** in `apply-log.jsonl`, with the state before and after. Refusals are logged too.
- **Read-only mode.** With `CENTREX_READ_ONLY=1`, `plan` and `apply` refuse every write.
- **Nothing leaves your machine** except the calls to your org's own region. No telemetry.

The details are in [docs/writing-safely.md](docs/writing-safely.md).

## Questions people ask

**Is there an MCP server for Genesys Cloud?**
Yes: Centrex. It gives an AI assistant the Genesys Cloud Platform API through six actions, with 3,301
operations in its catalog.

**Which AI assistants work with it?**
Claude Code is supported. GitHub Copilot in VS Code and Devin are in testing. See
[Connect it to your agent](#connect-it-to-your-agent).

**Can the assistant change my org without asking?**
No, unless you allow it. A write needs `apply`, and your client asks you before it runs `apply`. Keep `apply`
out of every allow-list. With `CENTREX_READ_ONLY=1` no write is possible at all.

**What can the assistant see and do?**
Only what the roles of the OAuth client you give it allow.

**Does my data leave my machine?**
Centrex calls only your org's own region. It sends no telemetry.

**Is it free?**
It is free to install and use. The licence is proprietary and the source code is not public.

**Does it replace CX as Code or Archy?**
No. See [What Centrex is not](#what-centrex-is-not). It does export and publish Architect flow files without
Archy: see [docs/writing-safely.md](docs/writing-safely.md).

## Documentation

- [Website: Centrex, the MCP server for Genesys Cloud](https://goateddev.com/centrex/)
  ([en español](https://goateddev.com/es/centrex/))
- [MCP server for Genesys Cloud: what Centrex covers and which clients work](https://goateddev.com/centrex/mcp-server/)
- [Safe writes: plan, approve, apply](https://goateddev.com/centrex/safe-writes/)
- [Use Claude with Genesys Cloud](https://goateddev.com/centrex/claude/), step by step
  ([en español](https://goateddev.com/es/centrex/claude/))
- [Use GitHub Copilot with Genesys Cloud](https://goateddev.com/centrex/github-copilot/), step by step
  ([en español](https://goateddev.com/es/centrex/github-copilot/))
- [Writing safely: plan, then apply](docs/writing-safely.md), including Architect flow files
- [Claude Code](docs/claude-code.md)
- [GitHub Copilot](docs/github-copilot.md)
- [Devin](docs/devin.md)
- [The method of the expert agent](docs/expert-method.md)
- [Reference: environment variables and the output folder](docs/reference.md)
- [Changelog](CHANGELOG.md)

## What Centrex is not

Centrex does not replace CX as Code (the Terraform provider for Genesys Cloud). It does not export or import a
whole org and it does not migrate configuration in bulk between orgs. It works on one org at a time, one
approved write at a time.

## Questions and problems

Open an [issue](https://github.com/KamiSama-97/centrex-docs/issues). Never paste a client secret, a token or
data of your org in an issue. To report a security problem, see [SECURITY.md](SECURITY.md).

## License

Centrex is proprietary software: free to install and use, not to copy, change or redistribute. See
[LICENSE](LICENSE). The documentation in this repository is covered by the same copyright.

Centrex is not affiliated with, endorsed by or sponsored by Genesys. Genesys and Genesys Cloud are trademarks of
Genesys Cloud Services, Inc.
