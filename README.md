<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/product-discovery</h1>
  <p>An agent skill that finds the problem, the cause and the missing cases before a feature is built.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/product-discovery"><img src="https://img.shields.io/npm/v/@turystack/product-discovery" alt="npm version" /></a>
    <a href="https://github.com/turystack/product-discovery-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/product-discovery-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/product-discovery-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/product-discovery">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/product-discovery">npm</a> ·
    <a href="https://github.com/turystack/product-discovery-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Product discovery skill — it guides the product decision before anything is documented, designed or coded. `turystack-harness` calls it on a new feature or a change of medium or large reach; a person can also ask for it to think an idea through.

- **Finds the problem and its cause**, and says it when the request does not reach them.
- **Twelve probes for the cases that usually appear only while coding:** time, two at once, regret, money, what already exists.
- **Suggests how the experience starts:** the flow and the pattern, from how people will use it.
- **Asks little:** at most three questions a round.
- **Always recommends:** every question and every finding comes with what it would do, and why.

## Installation

```bash
pnpm add -D @turystack/product-discovery
turystack skills --claude --skills product-discovery
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills product-discovery --claude --yes   # .claude/skills
npx @turystack/cli skills --skills product-discovery --codex --yes    # .codex/skills
```

It lands as `turystack-product-discovery` and is rewritten on every install: a project reads it and never edits it.

## Contents

- [Problem — what hurts, why, and whether this solves it](01-problem.md)
- [Edge cases — what usually appears only while coding](02-edge-cases.md)
- [Experience — how the frontend starts](03-experience.md)
- [Conversation — when it runs, how it asks, when it stops](04-conversation.md)
- [Skill manifest](SKILL.md)

## Where it sits

```text
turystack-harness                    which path a request takes
└── turystack-product-discovery      ← this skill: is it the right thing, and what is missing
    ├── turystack-blueprint          writes the decisions as rules and criteria
    └── turystack-ux-pattern         composes the screens it suggested
```

## Documentation

**https://tury.dev/libs/product-discovery**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/product-discovery-skill/blob/main/LICENSE) © Turystack
