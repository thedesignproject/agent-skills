# Agent Skills

<!-- yarkr:badges:start -->
[![Indexed on Yarkr](https://api.yarkr.com/functions/v1/api/api/v1/badges/repos/thedesignproject/agent-skills/version.svg)](https://yarkr.com/arks/thedesignproject/agent-skills)
<!-- yarkr:badges:end -->

A collection of knowledge, tips, and resources for the builder community on AI, Claude Code, and other developer tools.

## What's inside

Practical guides, skills, and references for getting the most out of AI-powered development tools.

## Download Build My Designer Brain

[**Download the skill ZIP**](https://github.com/thedesignproject/agent-skills/raw/refs/heads/main/downloads/build-my-designer-brain.zip) · [Setup instructions](guides/build-my-designer-brain.md)

Build your personal critique methods, AI working preferences, optional references and taste, and reusable lessons through a guided interview. No terminal needed for Claude upload.

1. Download the ZIP above. Keep it zipped for Claude.
2. In Claude, open **Customize → Skills → + → Create skill → Upload a skill** and select the ZIP. Enable the skill; file creation must be enabled.
3. Say: **“Use Build My Designer Brain to help me build my personal designer brain.”**

For local coding agents, unzip the download and install the complete folder using the [tool-specific instructions](guides/build-my-designer-brain.md#install-the-shared-skill). ChatGPT installation differs by surface; the ZIP is not a published ChatGPT plugin.

## Quick start: NPX Installation (Recommended)

```bash
# Install all skills — pick from an interactive list of every skill in the repo
npx skills add thedesignproject/agent-skills

# Install one skill
npx skills add thedesignproject/agent-skills -s <skill-name>

# Install several at once
npx skills add thedesignproject/agent-skills -s figma-use -s frontend-design
```

Add `-g` to install globally instead of into the current project. See `npx skills add --help` for the full flag list.

<!-- yarkr:install:start -->
## Install with Yarkr

This repo is indexed on [Yarkr](https://yarkr.com/arks/thedesignproject/agent-skills) as the ark [thedesignproject/agent-skills](https://yarkr.com/arks/thedesignproject/agent-skills), so its skills install into Claude Code, Codex, Cursor and other agent harnesses with one command.

### CLI

Install the whole ark, which Yarkr keeps equal to this repo:

```bash
npx yarkr-cli sync thedesignproject/agent-skills
```

Or add individual skills:

```bash
npx yarkr-cli add skill:thedesignproject/agent-skills/accessibility
npx yarkr-cli add skill:thedesignproject/agent-skills/agentic-design-systems
npx yarkr-cli add skill:thedesignproject/agent-skills/ai-component-metadata
```

No Node.js? `curl -fsSL https://yarkr.com/install.sh | sh` (macOS, Linux) or `irm https://yarkr.com/install.ps1 | iex` (Windows PowerShell) installs `yarkr` as a standalone binary; then type `yarkr` in place of `npx yarkr-cli`.

### MCP

Connect your agent to the ark over MCP:

```bash
npx yarkr-cli mcp add thedesignproject/agent-skills
```

Or point any MCP client at `https://api.yarkr.com/functions/v1/api/mcp/o/thedesignproject/agent-skills`.
<!-- yarkr:install:end -->

## Skills

Each skill activates in one of two ways, shown in the **How to use** column:

- **Slash command** — invoke it explicitly, e.g. `/create-prd path/to/transcript.md`.
- **Auto** — the skill triggers on its own when your request matches what it does.

| Skill | What it does | How to use |
|-------|--------------|------------|
| [accessibility](skills/accessibility/) | Audits and improves web accessibility following WCAG 2.2 — a11y reviews, screen reader support, keyboard navigation. | Auto — ask to "audit accessibility", "a11y audit", "WCAG compliance", or "make accessible". |
| [agentic-design-systems](skills/agentic-design-systems/) | Designs, scaffolds, extends, or audits a component library whose primary consumer is an AI agent. Generates machine-readable metadata for components, variants, tokens, and anti-patterns. | Auto — ask to build or make a design system AI-readable, define a component metadata schema, or scaffold a UI library for an LLM. |
| [ai-component-metadata](skills/ai-component-metadata/) | Generates AI-ready metadata for design system components. Analyzes structure and produces structured metadata so an agent knows when and how to use each one. | Auto — ask to generate AI-ready metadata for your design-system components. |
| [build-my-designer-brain](skills/build-my-designer-brain/) | Builds and evolves a personal designer brain with critique methods, AI working preferences, optional references and taste, and reusable lessons. | Auto — ask to build or update your personal designer brain. Includes a guided interview with write-ins and ranked priorities. |
| [business-kickoff-workshop](skills/business-kickoff-workshop/) | Prepares a customized 45-min Business Model Canvas workshop agenda from customer context before a call, or fills the BMC from a post-call transcript. | Auto — mention a kickoff call, BMC workshop, or business model canvas. |
| [caveman](skills/caveman/) | Ultra-compressed communication mode. Cuts token usage ~75% by speaking like caveman while keeping technical accuracy. Levels: lite, full, ultra. | `/caveman`, or say "caveman mode" / "be brief" / "less tokens". |
| [create-prd](skills/create-prd/) | Generate structured PRDs from feature request transcripts or descriptions. Researches your codebase for accurate technical scoping and optionally creates Linear projects and issues. | `/create-prd path/to/transcript.md` (or paste the request). Customize `company-context.md` first. |
| [create-skill](skills/create-skill/) | Authors new Cursor Agent Skills. Use when writing a new SKILL.md or asking how the skill format works. | Auto — ask to create a new skill or about `SKILL.md` structure. |
| [extract-design-system](skills/extract-design-system/) | Extracts design primitives (color, typography, spacing) from a public website and generates starter token files. | Auto — ask to extract design tokens or a design system from a website URL. |
| [figma-generate-design](skills/figma-generate-design/) | Translates an app page, view, or multi-section layout from code into Figma. Push existing pages into Figma without recreating by hand. | Auto — ask to build, write, or push a page/screen/modal to Figma. Pairs with `figma-use`. |
| [figma-use](skills/figma-use/) | Mandatory prerequisite before any `use_figma` MCP call. Foundational context that prevents common write/read failures in Figma. | Auto — loads before any write or scripted read in a Figma file. |
| [find-skills](skills/find-skills/) | Discovers and installs agent skills when you ask "is there a skill for X?" — surfaces things you didn't know existed. | Auto — ask "find a skill for X" or "how do I do X". |
| [frontend-design](skills/frontend-design/) | Creates distinctive, production-grade frontend interfaces with high design quality. Avoids the generic "AI aesthetic" of identical sans-serif + flat color UI. | Auto — ask to build web components, pages, or applications. |
| [marketing-psychology](skills/marketing-psychology/) | Applies psychology, mental models, and behavioral science to marketing — anchoring, social proof, scarcity, loss aversion, framing, nudge. | Auto — ask to apply psychology, persuasion, or behavioral science to marketing. |
| [pr-branch-naming](skills/pr-branch-naming/) | Generate a conventionally-named branch and PR title from a feature description, with optional one-step branch checkout and draft PR creation. | `/pr-branch-naming [feature description]`, or ask "what should I call this branch / PR?" |
| [presentation](skills/presentation/) | Create polished single-file HTML/CSS/JS slide deck presentations with animations, keyboard/click/swipe navigation, and progressive bullet reveal. | `/presentation [topic]`, or ask Claude to build a slide deck / pitch deck. |
| [prompt-engineer](skills/prompt-engineer/) | Writes, refactors, and evaluates LLM prompts — templates, structured output schemas, evaluation rubrics, test suites. | Auto — ask to write, refactor, or evaluate prompts (chain-of-thought, few-shot, system prompts). |
| [product-context-builder](skills/product-context-builder/) | Creates a connected context system across AGENTS.md, CLAUDE.md, PRODUCT.md, DESIGN.md, and project skills, grounded in the real repository. | Auto — ask to set up or improve AI context files for a product or repository. |
| [reveal-pdf-check](skills/reveal-pdf-check/) | Verifies Reveal.js PDF exports in Chrome or Chromium and checks rendered pages for missing or clipped content. | Auto — ask to create, edit, or deploy a Reveal.js deck, or troubleshoot `?print-pdf`. |
| [setup-chromatic](skills/setup-chromatic/) | Sets up Chromatic for Storybook components, application screens, or both, including agent MCP login, CI, and visual-review verification. | Auto — ask to "set up Chromatic" or "add visual regression testing with Chromatic". |
| [web-design-guidelines](skills/web-design-guidelines/) | Reviews UI code against Web Interface Guidelines — UX, accessibility, design conventions. | Auto — ask to "review my UI", "audit design", or "check my site against best practices". |
| [writing-skills](skills/writing-skills/) | Creates, edits, and verifies skills before deployment. Best practices, examples, graph conventions, subagent-based testing. | Auto — used when creating, editing, or testing skills. |

## Guides

| Guide | Description |
|-------|-------------|
| [build-my-designer-brain](guides/build-my-designer-brain.md) | Install the personal designer-brain skill, run the interview, and reuse the resulting knowledge in project work. |
| [pr-and-branch-naming](guides/github-for-designers/pr-and-branch-naming.md) | A simple convention for naming pull requests and branches when working on a client codebase, with an optional TDP prefix to make designer-authored work easy to spot. |

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Please note that this project follows a [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This project is licensed under the [MIT License](LICENSE).
