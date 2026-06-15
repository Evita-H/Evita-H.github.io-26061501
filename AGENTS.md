# AGENTS.md

This repository is empty — no code, no config, no toolchain yet.

## Starting point

- The repo has no files, no build system, no tests, no linter, no typechecker.
- An agent should initialize whatever toolchain is appropriate for the task before writing code.
- Commands like `npm init`, `cargo init`, `git init`, etc. should be used as needed based on the language/framework chosen for the task.
- There are no existing CI workflows, pre-commit hooks, or task runners to respect.

## Constraints

- Do not assume any particular language, framework, or tool is already available.
- Initialize the minimum viable tooling for the task before writing application code.
