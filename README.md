For months I haven't read most of the code my agents write for my clients. Rules hold the structure, tests check the behaviour, and I read code myself only where a mistake costs a lot or can't be undone: data migrations, changes to data, permissions.

Behind it: 11 years of production .NET, most of them on distributed systems, in corporate banking and on a rewards platform doing 100k+ transactions a day. That is why a green test alone has never been enough for me.

Client work, April to November 2026, counted:

- 265 pull requests merged, 24 releases, 13 codebases.
- Where the tracker could be read: 125 tickets finished, 6 reopened, none for a bug. That count misses bugs filed later as new tickets; I know of at least one.
- In the 141 pull requests whose history could be read: 129 changed product code, and 123 of those (95%) came with a test or an acceptance scenario. Checks stopped 36 of the 141 before merge, in ten of them an end-to-end scenario.
- Four of those codebases now hold 1,401 end-to-end scenarios. My pull requests added or changed 1,178 of them.

The method, and what these numbers do not show, are on [chrisdudek.com](https://chrisdudek.com).

I built the tools below and work with them. All are open source under MIT.

## [Lawcheck](https://github.com/krzysztofdudek/Lawcheck)

**Write your architecture rules once.** Then stop reading your agent's code to enforce them. Lawcheck holds your coding agent to them while it writes, before it ends its turn, and in CI. It runs on your machine, reads imports and other uses in twelve languages, and calls an AI model only when you ask it to review a rule written in prose. Try it: [lawcheck.dev](https://lawcheck.dev)

## [Jarl](https://github.com/krzysztofdudek/JarlSkill)

**Many agents, one branch to land on.** For a branch with more issues than one agent can hold in its head. Every finding becomes an issue, and each issue gets one worker in its own worktree. An issue closes only on evidence and a fresh reviewer's word. Your repository's check decides what lands; without one, the reviewers' testimony does, and Jarl says which.

## [Ratatoskr](https://github.com/krzysztofdudek/RatatoskrSkill)

**Plain words from the agent.** You follow what the agent is doing without reading code. It asks one sharp question at a time, and it wants a clear yes before anything that cannot be undone.

## [ResearcherSkill](https://github.com/krzysztofdudek/ResearcherSkill)

**One file, and your coding agent runs experiments.** You say what to optimise and how to measure it. It designs the experiments on its own branch, keeps what works and reverts what fails.

---

I take senior and lead roles on contract, remote from Kraków (CET), with a month's notice. [chrisdudek.com](https://chrisdudek.com) · [LinkedIn](https://www.linkedin.com/in/krzysztofdudek) · [X @chrisdudekdev](https://x.com/chrisdudekdev)
