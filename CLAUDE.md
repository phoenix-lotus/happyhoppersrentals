# CLAUDE.md — Happy Hoppers Rentals

This file provides context for AI assistants working on this codebase.

## Project Overview

**Happy Hoppers Rentals** is a rental business application. This repository is in its initial stage of development — no application code has been committed yet. This document should be updated as the project evolves.

## Repository Status

- **Current state:** Newly initialized — no source code, configuration files, or dependencies exist yet.
- **Remote:** `phoenix-lotus/happyhoppersrentals`

## Getting Started

When bootstrapping this project, the first contributor should:

1. Choose a tech stack and add the appropriate configuration files (e.g., `package.json`, `tsconfig.json`, `requirements.txt`, etc.)
2. Set up a directory structure following the conventions below
3. Add linting, formatting, and testing tooling
4. Update this file with specifics once decisions are made

## Development Guidelines

### Branch Naming

- Feature branches: `claude/<description>-<id>` or `feature/<description>`
- Bug fix branches: `fix/<description>`
- Always branch from the default branch

### Commit Messages

- Use clear, descriptive commit messages
- Start with a verb in imperative mood (e.g., "Add", "Fix", "Update", "Remove")
- Keep the subject line under 72 characters
- Add a body for non-trivial changes explaining *why*, not just *what*

### Code Style

- Follow the conventions of whichever language/framework is adopted
- Configure a linter and formatter before writing application code
- Prefer explicit over implicit
- Keep functions small and focused on a single responsibility

### Testing

- Write tests alongside new features
- Maintain test coverage for critical business logic (rental workflows, payments, scheduling)
- Run the full test suite before pushing

### Security

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Add `.env` files to `.gitignore`
- Validate all user input at system boundaries

## Updating This File

This CLAUDE.md should be kept up to date as the project grows. When adding significant new tooling, changing the project structure, or establishing new conventions, update the relevant sections here. Key things to document as they are decided:

- Tech stack and framework choices
- Directory structure and module organization
- Build, test, and deployment commands
- Environment setup instructions
- API patterns and data models
- Third-party service integrations
