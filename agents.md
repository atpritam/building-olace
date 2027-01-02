# How I build with agents

I built Olace with AI coding agents: Claude Code and Codex, usually several sessions at once on different parts of the product. The product code is private. This page shows the setup the agents work in, so you can judge the method.

## What an agent reads before it writes

- **One shared manual** for both agents, with a short entry file for each (`CLAUDE.md`, `AGENTS.md`). It holds only what every session needs.
- **One guidance file per area:** the app, the backend, the home service, AI turns, local models, public pages. It loads by itself when an agent opens a file in that area.
- **One written spec per contract that crosses repositories,** with a table that lists every copy, its test fixtures and its guard. An agent that changes one copy changes all of them.
- **A memory folder,** one fact per file, with an index loaded at the start of every session. It holds my decisions and the scars, never what the code already says.
- **Skills** for jobs that repeat, such as the health check of the product's metrics.

## Rules that came from failures

- **Reviews open with a verdict.** A reviewer that is asked to find problems always finds some. So I wrote down the bar (a broken core flow, data loss, a privacy leak, a billing error, a security hole, the app not starting), and a review reports only what crosses it.
- **The pass rule is set before the test.** A change to a prompt or a model is measured against the old one, and the result goes into a log, so the same experiment is not run twice.
- **Long runs save every result as it lands** and resume where they stopped. One run threw away 630 judged items before this rule existed.
- **One heavy job at a time.** Sessions that share the machine announce a heavy job before they start it. Parallel test runs had crashed the machine three times.
- **Each helper agent gets a model by difficulty:** a small one for lookups, a mid one for routine and research work, the strongest for judgment.
- **Targeted tests.** An agent runs the tests for the code it touched, and the full suite only before a release or after a change that cuts across the code.
- **An agent's "all clear" is checked,** not trusted.
- **Notes keep my words apart from the agent's reading of them,** with the date, so a remark about one case does not turn into a rule.

## What stays with me

I decide what gets built, try ideas, drop what fails and test what stays. The code has about 2,500 test files. I answer for all of it.

## Tooling I built for other people's agents

- [Olace skills](https://github.com/Olace-app/skills): two Agent Skills that let a coding agent install Olace, set up a local model, sign in and pair a phone, with two moments left to the person.
- Olace Bridge: one local address that speaks the OpenAI and Anthropic APIs, so Claude Code, Codex and other tools can run on the models on your computer.
- The Olace documentation is also served as plain markdown for agents: https://www.olace.app/docs/llms.txt

Back to [How I built Olace](README.md).
