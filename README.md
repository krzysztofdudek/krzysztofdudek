I build production software with coding agents. With the business I decide what the application should do, then I write the requirements, run the acceptance scenarios and ship the result.

Behind it are 11 years of production .NET, most of them on distributed systems, in corporate banking and on a rewards platform doing 100k+ transactions a day. That is why a green test alone has never been enough for me.

I built the tools below and work with them. All are open source under MIT.

## [Lawcheck](https://github.com/krzysztofdudek/Lawcheck)

**Write your architecture rules once.** Lawcheck holds your coding agent to them while it writes, before it ends its turn, and in CI. It runs on your machine, reads imports and other uses in twelve languages, and calls an AI model only when you ask it to review a rule written in prose. Try it: [lawcheck.dev](https://lawcheck.dev)

## [Jarl](https://github.com/krzysztofdudek/JarlSkill)

**Many agents, one branch to land on.** For a branch with more issues than one agent can hold in its head. Every finding becomes an issue, and each issue gets one worker in its own worktree. An issue closes only on evidence and a fresh reviewer's word. Your repository's check decides what lands; without one, the reviewers' testimony does, and Jarl says which.

## [Ratatoskr](https://github.com/krzysztofdudek/RatatoskrSkill)

**Plain words from the agent.** It asks one sharp question at a time, and it wants a clear yes before anything that cannot be undone.

## [ResearcherSkill](https://github.com/krzysztofdudek/ResearcherSkill)

**One file, and your coding agent runs experiments.** You say what to optimise and how to measure it. It designs the experiments on its own branch, keeps what works and reverts what fails.

---

I take senior and lead roles on contract, remote from Kraków (CET), with a month's notice. [chrisdudek.com](https://chrisdudek.com) · [LinkedIn](https://www.linkedin.com/in/krzysztofdudek) · [X @chrisdudekdev](https://x.com/chrisdudekdev)
