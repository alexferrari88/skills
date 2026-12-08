# Agent skills

Reusable skills for copywriting, research, tutoring, and automation. Each entry links to its `SKILL.md`, where you can find the workflow and any requirements specific to that skill.

## Install

Install a single skill in your current project.

```bash
npx skills add https://github.com/alexferrari88/skills --skill copy-critique
```

Install the full copywriting set.

```bash
npx skills add https://github.com/alexferrari88/skills \
  --skill copywriting-brief campaign-angles direct-response-copy copy-critique copy-test
```

Add `--global` to install for your user account across projects. Use `--agent codex` to target Codex or `--agent hermes-agent --copy` to install regular files for Hermes Agent. See the [supported agents and install paths](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## Skill catalog

### Copywriting

| Skill | Use it to |
| --- | --- |
| [`copywriting-brief`](copywriting-brief/SKILL.md) | Turn product facts, customer research, and offer terms into a brief with a defined audience, a supported promise, and a next action. |
| [`campaign-angles`](campaign-angles/SKILL.md) | Develop distinct ad concepts, hooks, and headline directions that the campaign can substantiate. |
| [`direct-response-copy`](direct-response-copy/SKILL.md) | Write sales emails, ads, landing pages, product listings, sales letters, and promotional scripts. |
| [`copy-critique`](copy-critique/SKILL.md) | Find where a draft loses a prospective buyer and prioritize revisions to its argument, proof, and call to action. |
| [`copy-test`](copy-test/SKILL.md) | Design split tests for copy, offers, and lead qualification, or interpret results against the business outcome. |

### Research and problem solving

| Skill | Use it to |
| --- | --- |
| [`hermes-deep-research`](hermes-deep-research/SKILL.md) | Run multi-source research in Hermes, verify consequential claims, and synthesize the findings into a report. |
| [`local-web-extract`](local-web-extract/SKILL.md) | Extract full web content with self-hosted Firecrawl and a Crawl4AI fallback. |
| [`ambitious-problem-solving`](ambitious-problem-solving/SKILL.md) | Improve a plan or workflow by clarifying the outcome, testing assumptions against primary evidence, and borrowing methods from other fields. |

### Teaching and learning

| Skill | Use it to |
| --- | --- |
| [`teach`](teach/SKILL.md) | Run adaptive tutoring sessions with practice, feedback, transfer, spaced review, and persistent learning records. |
| [`socratic-argument-tutor`](socratic-argument-tutor/SKILL.md) | Help a learner examine, defend, or stress-test a concrete argument through guided dialogue. |
| [`high-efficiency-learning-design`](high-efficiency-learning-design/SKILL.md) | Design or audit mastery-based curricula, prerequisite sequences, practice, and retention. |

### Agent tooling and automation

| Skill | Use it to |
| --- | --- |
| [`agy-cli`](agy-cli/SKILL.md) | Run Antigravity CLI sessions and non-interactive prompts, discover models, and manage plugins. |
| [`dspy-hermes-runtime-auth`](dspy-hermes-runtime-auth/SKILL.md) | Reuse Hermes Agent's active provider, endpoint, and credentials in DSPy without duplicating API keys. |
| [`dspy-rlm-hermes-runtime-auth`](dspy-rlm-hermes-runtime-auth/SKILL.md) | Decide when to use DSPy RLM for long-context work and run it with Hermes runtime authentication. |
| [`tasker`](tasker/SKILL.md) | Build and debug Android automations with Tasker profiles, tasks, scenes, JavaScriptlets, and intents. |

## License

[MIT](LICENSE).
