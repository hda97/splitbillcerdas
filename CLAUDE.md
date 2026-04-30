# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**splitbillcerdas** is a smart bill-splitting application ("cerdas" means "smart" in Indonesian/Malay). The tech stack is not yet decided.

## Development Workflow

This project uses a PRP (Product Requirements Prompt) workflow for AI-assisted feature development:

1. Describe the feature you want to build in plain language
2. Run `/generate-prp "your feature description"` — Claude researches the codebase and writes a PRP to `PRPs/<feature-name>.md`
3. Review and edit the PRP, resolving any Open Questions before proceeding
4. Run `/execute-prp PRPs/<feature-name>.md` — Claude implements the feature step-by-step with validation gates

## Directory Reference

- `.claude/commands/` — custom slash commands (`/generate-prp`, `/execute-prp`)
- `.claude/skills/` — reusable behavioral skills (e.g. `/skills humanizer` for user-facing copy)
- `PRPs/` — one PRP per feature; `TEMPLATE.md` is the blank base
- `examples/` — code patterns and conventions; populate this as the codebase grows

## Stack and Conventions

Once the stack is chosen, replace this section with: build/lint/test commands, architecture overview, folder layout, and state management approach.
