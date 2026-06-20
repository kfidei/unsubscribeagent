# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## Project status

This repository is in its initial state. It currently contains only a
`LICENSE` file (MIT) — no source code, build tooling, or tests have been
added yet.

## Intent

Per the repository description, `unsubscribeagent` is meant to become an
agent that helps a user **unsubscribe from mailing lists / services they
haven't engaged with in the last 6 months** (e.g. by scanning an inbox,
identifying low-engagement senders, and automating unsubscribe actions).

No tech stack, architecture, or directory layout has been decided yet.

## Working in this repo

- There is no established structure, build system, or test suite to follow
  yet — don't assume conventions that aren't present in the repo.
- When the first real code is added (language, framework, package manager,
  etc.), update this file with:
  - Project structure and key modules/files
  - How to install dependencies, run, build, and test the project
  - Linting/formatting commands and code style conventions
  - Any environment variables or credentials required (e.g. for email
    provider access) and how they should be configured/mocked for
    development
- Given the project's purpose, be especially careful with any code that
  performs **destructive or hard-to-reverse actions** against a real inbox
  (deleting emails, unsubscribing, mass-archiving). Favor dry-run/preview
  modes and explicit confirmation before wiring up real account access.
