<div align="center">

### Krzysztof Dudek

Senior Software Engineer | I build with AI agents and prove their work

Ten years of production distributed systems in .NET, Kafka and Kubernetes, banking and betting scale. Now I work out how far you can let agents go on their own and what has to be there to check them. Yggdrasil, Jarl and ResearcherSkill are what I use for that. All open source, MIT.

[chrisdudek.com](https://chrisdudek.com) · [LinkedIn](https://www.linkedin.com/in/krzysztofdudek) · [X @chrisdudekdev](https://x.com/chrisdudekdev)

</div>

---

Where this is going: from proving AI-written code is right before it ships, to proving it actually worked once it's live. Better prompts don't hold, and agents won't enforce correctness on their own.

Behind it: ten years of production distributed systems (.NET, Kafka, Kubernetes), banking and betting scale. That is where my bar for enterprise quality comes from, and why a green test alone has never convinced me.

Jarl is the loop. Yggdrasil is the law. Grain is the survey. Those three are the core, and they ship under one version number, built and tested against each other. Each of them works alone. You are the client: you order a result, get it back in plain words, and only you can lower or veto a rule. An agent raises law inside one component on its own; law that reaches a whole type of code runs as advice until you admit it, in one batch, when the work closes. [The core's shared contracts, on one page.](https://krzysztofdudek.github.io/Yggdrasil/family-contracts)

Start at the step where it hurts.

## Jarl

**[The loop.](https://github.com/krzysztofdudek/JarlSkill)** For a branch with more issues than one agent can hold in its head. Every finding becomes an issue, each issue gets one worker in its own worktree, and nothing closes without evidence and a fresh reviewer's word. Where your repository has a check, the check decides what lands. Without one, the loop lands on the reviewers' testimony and tells you so.

## Yggdrasil

**[Say it once.](https://github.com/krzysztofdudek/Yggdrasil)** A rule you write holds in every session after, and the agent has to satisfy it before it moves on. Free local checks, keyless CI. It is the law: the architecture graph, the rules over it, and the log of why each one exists.

## Grain

**[The conventions nobody wrote down.](https://github.com/krzysztofdudek/Grain)** Point it at a repository nobody has annotated and it writes the first architecture graph from the code and the history: the components you actually have, what depends on what, and the rules your own code already keeps, each with the count of places that break it today. Yggdrasil accepts the proposal with one command. Grain measures and never blocks. It earns its keep the moment you are about to write law.

### Add-ons

Three add-ons attach to the agent, not to the graph. Each works alone and keeps its own version number.

**[Ratatoskr](https://github.com/krzysztofdudek/RatatoskrSkill)**: a translator between you and your codebase, so you follow what it's doing in plain words, not code.

**[Urd](https://github.com/krzysztofdudek/UrdSkill)**: consults the source of truth and asks instead of guessing.

**[Researcher](https://github.com/krzysztofdudek/ResearcherSkill)**: one file, and your coding agent becomes a scientist. It designs experiments, discards what fails and keeps what works. The experiments behind the numbers I publish.
