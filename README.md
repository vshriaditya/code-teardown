# Code Teardown

Code Teardown is a Codex skill that turns any codebase into a beautiful, self-contained HTML course that explains how the code works to non-technical people.

Point it at a repo and it generates a scroll-based, interactive walkthrough with:

- Plain-English translations of real code
- Animated architecture and data-flow visuals
- Embedded quizzes that test practical understanding
- Glossary tooltips for unfamiliar technical terms
- A polished single-file HTML output that can be shared or opened locally

## What This Repo Does

This repository contains the skill definition, prompt instructions, and reference material needed for Codex to generate those interactive teardown courses.

It is designed for people who:

- Build with AI coding tools but want to understand the code underneath
- Need to debug, steer, and improve AI-generated projects more confidently
- Want a practical mental model of a codebase without reading dense technical docs

## Who It's For

Code Teardown is built for "vibe coders": people who create software by collaborating with AI, often without a traditional computer science background.

The goal is not to turn someone into a full-time engineer. The goal is to help them:

- Understand what their app is doing under the hood
- Make better product and architecture decisions
- Catch weak AI suggestions before they cause problems
- Build enough vocabulary to communicate clearly with coding agents

## What The Generated Course Looks Like

The generated output is a single HTML file with no app setup required. A typical course includes:

- Scroll-based modules with progress tracking
- Code-to-English translation blocks using real project code
- Interactive diagrams and animated message flows
- Component "group chats" that explain system behavior
- Applied quizzes focused on debugging and decision-making

## Repository Structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── design-system.md
    └── interactive-elements.md
```

## Key Files

- `SKILL.md` defines the behavior, teaching philosophy, output requirements, and workflow for the skill
- `agents/openai.yaml` provides the agent-facing metadata and default prompt
- `references/design-system.md` captures the visual system for generated courses
- `references/interactive-elements.md` documents the interaction patterns used in the HTML output

## How To Use It

Install this repo as a Codex skill, then invoke it from inside any project you want to understand.

### Example prompts

- `Turn this codebase into an interactive course`
- `Explain this project as a visual walkthrough`
- `Teach me how this repo works`
- `Make a code teardown from this GitHub project`

## Why This Is Useful

Most code explanations are written for engineers. Code Teardown is different: it explains software in a way that helps non-technical builders make practical use of the knowledge immediately.

Instead of abstract lectures, it answers questions like:

- What happens when a user clicks this button?
- Which files are responsible for this feature?
- Where would I look if this breaks?
- What should I ask my coding agent to change?

## Origin

Originally built by [Zara](https://x.com/zarazhangrui) for Claude Code, then adapted here for Codex.
