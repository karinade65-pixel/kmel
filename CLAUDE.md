# CLAUDE.md - AI Assistant Guidelines for kmel

This file provides guidance for AI assistants working on the `kmel` repository.

## Project Status

**Current State**: New/Empty Repository
**Last Updated**: January 2026

This repository is newly initialized and awaiting initial project setup. As the codebase develops, this document should be updated to reflect the current architecture, conventions, and workflows.

---

## Repository Information

- **Repository**: karinade65-pixel/kmel
- **Primary Branch**: `main` (to be established)
- **Development Branches**: Feature branches prefixed with `claude/` for AI-assisted development

---

## Quick Reference

### Common Commands

```bash
# Git operations
git status                    # Check current state
git add <files>               # Stage changes
git commit -m "message"       # Commit with message
git push -u origin <branch>   # Push to remote

# Once project is initialized, add build/test commands here
```

### File Structure (Template)

```
kmel/
├── CLAUDE.md           # This file - AI assistant guidelines
├── README.md           # Project documentation
├── .gitignore          # Git ignore rules
├── src/                # Source code (when created)
├── tests/              # Test files (when created)
└── docs/               # Additional documentation (if needed)
```

---

## Development Guidelines

### Code Style & Conventions

When setting up and developing this project, follow these conventions:

1. **Code Quality**
   - Write clean, readable, self-documenting code
   - Follow language-specific style guides (ESLint, Prettier, Black, etc.)
   - Keep functions small and focused on a single responsibility
   - Use meaningful variable and function names

2. **Documentation**
   - Add inline comments only for complex logic
   - Maintain README.md with project overview and setup instructions
   - Update this CLAUDE.md as the project evolves

3. **Git Practices**
   - Write clear, descriptive commit messages
   - Use conventional commit format when appropriate: `type: description`
     - `feat:` - new features
     - `fix:` - bug fixes
     - `docs:` - documentation changes
     - `refactor:` - code refactoring
     - `test:` - adding or updating tests
     - `chore:` - maintenance tasks
   - Keep commits atomic and focused

4. **Security**
   - Never commit secrets, API keys, or credentials
   - Use environment variables for sensitive configuration
   - Review code for common vulnerabilities (OWASP Top 10)

### Testing Requirements

- Write tests for new functionality
- Ensure tests pass before committing
- Aim for reasonable test coverage

---

## AI Assistant Instructions

### When Working on This Repository

1. **First Steps**
   - Read this CLAUDE.md file to understand current project state
   - Check existing files and structure before making changes
   - Understand the context of the task being requested

2. **Making Changes**
   - Prefer editing existing files over creating new ones
   - Keep changes focused and minimal
   - Avoid over-engineering solutions
   - Test changes when possible

3. **Git Operations**
   - Always verify branch before committing
   - Use descriptive commit messages
   - Push to the designated feature branch

4. **Communication**
   - Explain what changes are being made and why
   - Report any issues or blockers encountered
   - Ask for clarification when requirements are unclear

### Project Setup Checklist

When initializing this project, consider:

- [ ] Define project purpose and scope
- [ ] Choose technology stack
- [ ] Create README.md with project description
- [ ] Set up .gitignore for the chosen tech stack
- [ ] Initialize package manager (npm, pip, cargo, etc.)
- [ ] Configure linting and formatting tools
- [ ] Set up testing framework
- [ ] Create basic project structure
- [ ] Add CI/CD configuration (if needed)

---

## Architecture & Design

*This section should be updated once the project architecture is defined.*

### Components

- To be documented

### Data Flow

- To be documented

### Key Dependencies

- To be documented

---

## Troubleshooting

### Common Issues

*Document common issues and solutions as they arise.*

---

## Maintenance Notes

### Updating This Document

This CLAUDE.md file should be updated when:
- New major features or components are added
- Development workflows change
- New conventions are established
- Important architectural decisions are made

Keep this document concise but comprehensive enough to onboard a new AI assistant quickly.
