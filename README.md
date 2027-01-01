# Zac Hamann

I taught myself to program, and in five years I went from intern to owner of the software platform at an investment advisory firm. I'm its sole developer, and I design, build, and run the applications every employee at the firm works in and the ones hundreds of clients use.

After hours I ship my own products and open-source tools with coding agents that I set up and direct, and I've merged hundreds of pull requests this way. I write up what I've learned about getting good work out of agents on [my blog](https://zhamann.com/blog/).

I think most limitations aren't real, and AI is removing more of them. What's left is having the creativity and agency to decide what to do with the time it gives back.

Everything below is written up in more detail at **[zhamann.com](https://zhamann.com)**.

## Products

- **[Kilo](https://textkilo.com)** is an agentic fitness coach in iMessage. It writes your lifting and running program, sends each day's workout, and adjusts the plan when your week changes. ([How it's built](https://zhamann.com/projects/kilo/))
- **[RaceNear](https://racenear.com)** shows the running races around your town, soonest first, with what each one costs. Its MCP server lets assistants like Claude answer race questions with no sign-in. ([How it's built](https://zhamann.com/projects/racenear/))
- **[Recounted](https://recounted.org)** teaches the Bible one passage at a time, with year-long reading plans to follow or print. ([How it's built](https://zhamann.com/projects/recounted/))

## Open source

- **[jethro](https://github.com/zhamann/jethro)** is cron for AI agents. It runs your scripts on a schedule on a machine you control, laptop or server, and lets them call Claude Code or Codex in a sandbox under the sign-in you already have, so it needs no API key. Rust. ([Write-up](https://zhamann.com/projects/jethro/))
- **[jericho](https://github.com/zhamann/jericho)** is a to-do list in your Mac's menu bar that coding agents fill in when they need you. Check off a step, and the agent that was waiting gets back to work. Swift. ([Write-up](https://zhamann.com/projects/jericho/))
- **[goshen](https://github.com/zhamann/goshen)** deploys web apps to your own server with one command. A short file in the app's repo says what it needs, and goshen sets up Docker, HTTPS and the database on a fresh Ubuntu server. It runs zhamann.com and RaceNear. Rust. ([Write-up](https://zhamann.com/projects/goshen/))
- **[yehi](https://github.com/zhamann/yehi)** renders video from one JSON file on the GPU, with no browser. Nine seconds of 1080x1920 renders in about 1.5 s on an Apple M4. Rust and wgpu. ([Write-up](https://zhamann.com/projects/yehi/))
- **[beka](https://github.com/zhamann/beka)** lets an AI agent answer questions about your household's money from your real records, kept in one local SQLite file with no bank login. Rust. ([Why I built it](https://zhamann.com/projects/beka/))
- **[manna](https://github.com/zhamann/manna)** is a self-hosted recipe app built for cooking from. Paste a link to import a recipe, then cook it one step at a time on your phone. One Docker container, one SQLite file, no accounts. TypeScript. ([Write-up](https://zhamann.com/projects/manna/))
- **[skills](https://github.com/zhamann/skills)** are the four agent skills I use on almost every project, for code, prose, prompts and pull requests. Each is one Markdown file with no scripts. Install one with `npx skills add zhamann/skills --skill write`. ([Why they work the way they do](https://zhamann.com/blog/tell-your-agent-what-you-want/))

## Get in touch

Need software built for your business? I consult as [Artios](https://artios.dev). Otherwise, ask me how any of it works at [contact@zhamann.com](mailto:contact@zhamann.com), or find me on [X](https://x.com/devzham) and [LinkedIn](https://www.linkedin.com/in/zhamann).
