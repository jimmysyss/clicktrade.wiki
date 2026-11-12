# Agent-Agnostic Skills

This folder contains skill definitions that can be used by any AI agent
(regardless of framework or host) to work effectively on this project.

## Purpose

Skills here are written in plain markdown so they are portable across
agent hosts (Claude Code, Copilot, custom agents, etc.). They encode
project-specific conventions, workflows, and context that an agent would
otherwise have to re-learn from the repository.

## Conventions

- One skill per file: `skills/<skill-name>.md`
- Each skill file should contain:
  - **Purpose** — what the skill helps an agent do
  - **When to use** — triggers / situations
  - **Instructions** — steps the agent should follow
  - **Context pointers** — relevant files, sections, and decisions in this repo

## Current skills

None yet. Add skills as recurring agent tasks are identified (e.g.,
"add a new spec page", "update the sidebar", "summarize an open decision").
