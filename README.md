<div align="center">

### Krzysztof Dudek

Senior Software Engineer | I build with AI agents and prove their work

Ten years of production distributed systems in .NET, Kafka and Kubernetes, banking and betting scale. Now I work out how far you can let agents go on their own and what has to be there to check them. Lawcheck, Jarl, Ratatoskr and ResearcherSkill are what I use for that. All open source, MIT.

[chrisdudek.com](https://chrisdudek.com) · [LinkedIn](https://www.linkedin.com/in/krzysztofdudek) · [X @chrisdudekdev](https://x.com/chrisdudekdev)

</div>

---

Where this is going: from proving AI-written code is right before it ships, to proving it actually worked once it's live. Better prompts don't hold, and agents won't enforce correctness on their own.

Behind it: ten years of production distributed systems (.NET, Kafka, Kubernetes), banking and betting scale. That is where my bar for enterprise quality comes from, and why a green test alone has never convinced me.

For months I haven't read most of the code my agents write for my clients. Rules hold the structure, tests check the behaviour, and I read code only where a mistake costs a lot or can't be undone.

## Lawcheck

**[Write your architecture rules once.](https://github.com/krzysztofdudek/Lawcheck)** Then stop reading your agent's code to enforce them. Lawcheck holds your coding agent to them while it writes, before it ends its turn, and in CI. It reads imports and other uses in twelve languages. It is free under MIT and runs on your machine. It calls an AI model only when you ask it to review a rule written in prose. [lawcheck.dev](https://lawcheck.dev)

## Jarl

**[The loop.](https://github.com/krzysztofdudek/JarlSkill)** For a branch with more issues than one agent can hold in its head. Every finding becomes an issue, each issue gets one worker in its own worktree, and nothing closes without evidence and a fresh reviewer's word. Where your repository has a check, the check decides what lands. Without one, the loop lands on the reviewers' testimony and tells you so.

## Ratatoskr

**[Plain words from the agent.](https://github.com/krzysztofdudek/RatatoskrSkill)** You follow what the agent is doing without reading code. It asks one sharp question at a time, and it wants a clear yes before anything that cannot be undone.

## Researcher

**[One file, and your coding agent becomes a scientist.](https://github.com/krzysztofdudek/ResearcherSkill)** It designs experiments, discards what fails and keeps what works. The experiments behind the numbers I publish.
