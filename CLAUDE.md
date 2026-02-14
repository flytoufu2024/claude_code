# CLAUDE.md

This file provides guidance for AI assistants working with the `claude_code` repository.

## Repository Overview

- **Repository**: `flytoufu2024/claude_code`
- **Status**: Newly initialized repository (no existing source code yet)
- **Purpose**: To be determined as the project develops

## Project Structure

This is currently an empty Git repository. As the project evolves, this section should be updated to reflect the directory layout, key modules, and architecture.

```
claude_code/
├── CLAUDE.md          # This file — AI assistant guidance
└── .git/              # Git metadata
```

## Development Workflow

### Git Conventions

- **Default branch**: Not yet established (first commit pending)
- **Branch naming**: Feature branches should use descriptive names (e.g., `feature/add-auth`, `fix/login-bug`)
- **Commit messages**: Use clear, imperative-mood messages (e.g., "Add user authentication", "Fix null pointer in parser")
- **Pull requests**: All changes should go through PR review before merging to the main branch

### Setting Up

```bash
git clone <repository-url>
cd claude_code
# Additional setup steps to be documented as the project develops
```

## Coding Conventions

As the project develops, document the following here:

- **Language(s)**: TBD
- **Style guide**: TBD
- **Linting**: TBD
- **Formatting**: TBD
- **Testing framework**: TBD

## Commands Reference

As build tooling is added, document key commands here:

```bash
# Example placeholders — replace with actual commands when tooling is configured
# npm install        # Install dependencies
# npm run build      # Build the project
# npm test           # Run tests
# npm run lint       # Run linter
```

## Architecture

Document the high-level architecture, key design patterns, and module boundaries here as the project takes shape.

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before writing** — Always read existing files before proposing modifications
2. **Minimal changes** — Only make changes that are directly requested or clearly necessary
3. **No over-engineering** — Keep solutions simple; avoid adding unnecessary abstractions
4. **Security first** — Never introduce vulnerabilities (injection, XSS, etc.)
5. **Update this file** — Keep CLAUDE.md current as the project evolves, especially when adding new tooling, dependencies, or architectural patterns
6. **Test changes** — Run the test suite before considering work complete
7. **Follow existing patterns** — Match the style and conventions already established in the codebase
