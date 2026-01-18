# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants (like Claude) working with this codebase. It outlines the project structure, development workflows, coding conventions, and best practices to ensure efficient and consistent contributions.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Setup](#development-setup)
4. [Development Workflows](#development-workflows)
5. [Coding Conventions](#coding-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Git Workflow](#git-workflow)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

### Purpose
<!-- Describe what this project does and its main purpose -->
*To be filled: Add project description, goals, and target audience*

### Tech Stack
<!-- List the main technologies, frameworks, and tools used -->
*To be filled: e.g., Node.js, React, TypeScript, PostgreSQL, etc.*

### Project Status
<!-- Current development phase and maturity level -->
*To be filled: e.g., Alpha, Beta, Production, Active Development*

### Key Dependencies
<!-- List critical dependencies and their versions -->
*To be filled: Add package.json or requirements.txt highlights*

---

## Codebase Structure

### Directory Layout

```
/
├── src/              # Source code
│   ├── components/   # UI components (if applicable)
│   ├── services/     # Business logic and services
│   ├── utils/        # Utility functions and helpers
│   ├── types/        # Type definitions
│   └── config/       # Configuration files
├── tests/            # Test files
├── docs/             # Additional documentation
├── scripts/          # Build and utility scripts
├── public/           # Static assets (if applicable)
└── dist/             # Build output (generated)
```

*Note: Update this structure as the project evolves*

### Key Files and Their Purpose

| File/Directory | Purpose | When to Modify |
|---------------|---------|----------------|
| `README.md` | Project documentation and setup instructions | When adding features or changing setup |
| `package.json` | Node.js dependencies and scripts | When adding/updating dependencies |
| `.gitignore` | Git ignore patterns | When excluding new file types |
| `tsconfig.json` | TypeScript configuration | When changing TS settings |
| `.env.example` | Environment variable template | When adding new env vars |

---

## Development Setup

### Prerequisites
<!-- List required software and versions -->
```bash
# To be filled: e.g.,
# Node.js >= 18.x
# npm >= 9.x
# PostgreSQL >= 14.x
```

### Initial Setup
```bash
# Clone the repository
git clone <repository-url>
cd Claude

# Install dependencies
npm install  # or: yarn install, pnpm install

# Set up environment variables
cp .env.example .env
# Edit .env with your local configuration

# Run database migrations (if applicable)
npm run migrate

# Start development server
npm run dev
```

### Environment Variables
<!-- Document required environment variables -->
| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `NODE_ENV` | Environment mode | Yes | `development` |
| `PORT` | Server port | No | `3000` |
| `DATABASE_URL` | Database connection string | Yes | - |

---

## Development Workflows

### Feature Development
1. **Create a feature branch** from the main branch
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Implement the feature** following coding conventions

3. **Write tests** for new functionality

4. **Run tests locally**
   ```bash
   npm test
   npm run lint
   ```

5. **Commit changes** with clear messages
   ```bash
   git add .
   git commit -m "feat: add user authentication"
   ```

6. **Push and create PR**
   ```bash
   git push -u origin feature/your-feature-name
   ```

### Bug Fix Workflow
1. Create a bug fix branch: `git checkout -b fix/issue-description`
2. Reproduce the bug with a test case
3. Fix the issue
4. Verify the fix with tests
5. Commit with descriptive message: `git commit -m "fix: resolve login timeout issue"`

### Code Review Process
- All changes require review before merging
- Address review comments promptly
- Keep PRs focused and reasonably sized
- Update documentation if needed

---

## Coding Conventions

### General Principles
- **Write clear, self-documenting code** with meaningful names
- **Keep functions small and focused** (single responsibility)
- **Prefer immutability** where possible
- **Handle errors explicitly** with proper error messages
- **Comment "why" not "what"** - code should explain what it does

### Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Variables | camelCase | `userName`, `isActive` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Functions | camelCase, verb-based | `getUserById()`, `calculateTotal()` |
| Classes | PascalCase | `UserService`, `OrderController` |
| Interfaces/Types | PascalCase with "I" prefix (optional) | `User`, `IUserRepository` |
| Files | kebab-case | `user-service.ts`, `auth-middleware.ts` |

### Code Style
```typescript
// Use async/await over promises
async function fetchUser(id: string): Promise<User> {
  const user = await db.users.findById(id);
  if (!user) {
    throw new Error(`User ${id} not found`);
  }
  return user;
}

// Prefer early returns
function processOrder(order: Order): void {
  if (!order.isValid()) {
    return;
  }

  if (order.isPaid()) {
    shipOrder(order);
  }
}

// Use destructuring
const { name, email } = user;

// Prefer const over let
const maxRetries = 3;
```

### TypeScript Guidelines
- **Enable strict mode** in tsconfig.json
- **Avoid `any` type** - use `unknown` if type is truly unknown
- **Define interfaces for objects** passed across boundaries
- **Use type guards** for runtime type checking
- **Leverage union types** and type narrowing

---

## Testing Strategy

### Test Structure
```
tests/
├── unit/          # Unit tests for individual functions/classes
├── integration/   # Integration tests for combined components
└── e2e/           # End-to-end tests for user workflows
```

### Testing Guidelines
- **Write tests before or alongside code** (TDD encouraged)
- **Follow AAA pattern**: Arrange, Act, Assert
- **Test behavior, not implementation**
- **Mock external dependencies** in unit tests
- **Use descriptive test names** that explain the scenario

### Example Test
```typescript
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a new user with valid data', async () => {
      // Arrange
      const userData = { name: 'John Doe', email: 'john@example.com' };

      // Act
      const user = await userService.createUser(userData);

      // Assert
      expect(user).toHaveProperty('id');
      expect(user.name).toBe(userData.name);
      expect(user.email).toBe(userData.email);
    });

    it('should throw error when email already exists', async () => {
      // Arrange
      const userData = { name: 'Jane Doe', email: 'existing@example.com' };

      // Act & Assert
      await expect(userService.createUser(userData))
        .rejects.toThrow('Email already exists');
    });
  });
});
```

### Test Commands
```bash
npm test              # Run all tests
npm test -- --watch   # Run tests in watch mode
npm run test:unit     # Run only unit tests
npm run test:coverage # Run tests with coverage report
```

---

## Git Workflow

### Branch Naming Convention
- **Feature branches**: `feature/short-description` or `feat/short-description`
- **Bug fixes**: `fix/issue-description` or `bugfix/issue-description`
- **Hotfixes**: `hotfix/critical-issue`
- **Documentation**: `docs/what-changed`
- **Refactoring**: `refactor/what-changed`
- **Claude branches**: `claude/description-{session-id}`

### Commit Message Format
Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code refactoring without changing functionality
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependency updates

**Examples:**
```bash
feat(auth): add password reset functionality

Implement password reset flow with email verification.
- Add reset token generation
- Create reset email template
- Add reset form validation

Closes #123

---

fix(api): resolve race condition in user creation

The concurrent user creation was causing duplicate email errors.
Fixed by adding transaction isolation.
```

### Commit Best Practices
- **Keep commits atomic** - one logical change per commit
- **Write clear commit messages** - explain why, not just what
- **Commit working code** - don't commit broken code
- **Don't commit secrets** - use .env files for sensitive data

### Pull Request Guidelines
1. **Title**: Clear, descriptive summary of changes
2. **Description**:
   - What changes were made
   - Why the changes were needed
   - Any relevant context or decisions
3. **Testing**: Describe how changes were tested
4. **Screenshots**: Include for UI changes
5. **Breaking Changes**: Clearly document if applicable

---

## Common Tasks

### Adding a New Feature
```bash
# 1. Create feature branch
git checkout -b feature/new-feature

# 2. Implement feature with tests
# ... code ...

# 3. Run tests and linting
npm test
npm run lint

# 4. Commit changes
git add .
git commit -m "feat: add new feature"

# 5. Push to remote
git push -u origin feature/new-feature
```

### Updating Dependencies
```bash
# Check for outdated packages
npm outdated

# Update specific package
npm update package-name

# Update all packages (careful!)
npm update

# After updating, test thoroughly
npm test
```

### Running in Production Mode
```bash
# Build for production
npm run build

# Run production build
NODE_ENV=production npm start
```

### Database Migrations
```bash
# Create new migration
npm run migrate:create -- migration-name

# Run pending migrations
npm run migrate:up

# Rollback last migration
npm run migrate:down
```

---

## Troubleshooting

### Common Issues

#### Issue: Dependencies not installing
**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

#### Issue: Tests failing locally
**Solution:**
- Ensure environment variables are set correctly
- Check database is running and accessible
- Clear test database: `npm run test:db:reset`
- Update test snapshots if needed: `npm test -- -u`

#### Issue: Port already in use
**Solution:**
```bash
# Find process using port
lsof -i :3000

# Kill process
kill -9 <PID>

# Or use different port
PORT=3001 npm start
```

---

## AI Assistant Guidelines

### When Working on This Codebase

#### Before Making Changes
1. **Always read files before modifying** - Never propose changes to code you haven't read
2. **Check for existing patterns** - Follow established conventions in the codebase
3. **Review recent commits** - Understand recent changes with `git log --oneline -20`
4. **Understand the context** - Read related files to understand impact

#### Making Changes
1. **Create feature branches** - Never work directly on main/master
2. **Follow naming conventions** - Use established patterns for files, functions, and variables
3. **Write tests** - Add tests for new functionality or bug fixes
4. **Keep changes focused** - One logical change per commit
5. **Avoid over-engineering** - Only make requested changes, don't add unnecessary features
6. **Don't add extra features** - Don't refactor unrelated code or add unsolicited improvements

#### Code Quality
1. **Security first** - Watch for vulnerabilities (SQL injection, XSS, command injection, etc.)
2. **Handle errors properly** - Add appropriate error handling and validation
3. **Add comments sparingly** - Only comment complex logic or "why" explanations
4. **Maintain consistency** - Match existing code style and patterns
5. **Clean up unused code** - Remove unused imports, variables, and functions

#### Testing and Validation
1. **Run tests before committing** - `npm test` or equivalent
2. **Run linter** - `npm run lint` or equivalent
3. **Manual testing** - Test your changes in development environment
4. **Check build** - Ensure `npm run build` succeeds

#### Git Operations
1. **Write clear commit messages** - Follow Conventional Commits format
2. **Review diff before committing** - Use `git diff` to review changes
3. **Create descriptive PRs** - Include context, testing steps, and rationale
4. **Respect branch restrictions** - Push to designated Claude branches only
5. **Handle push failures gracefully** - Retry with exponential backoff for network issues

#### Communication
1. **Ask when uncertain** - Use AskUserQuestion tool for clarification
2. **Explain your approach** - Share reasoning for significant decisions
3. **Report issues clearly** - Document errors with full context
4. **Suggest improvements** - When you see potential issues, bring them up
5. **Be concise** - Keep responses focused and actionable

#### What NOT to Do
- ❌ Don't commit secrets or credentials
- ❌ Don't use force push unless explicitly requested
- ❌ Don't skip hooks (--no-verify) unless requested
- ❌ Don't make breaking changes without discussion
- ❌ Don't add emojis unless requested
- ❌ Don't create unnecessary documentation files
- ❌ Don't refactor code that isn't part of the task
- ❌ Don't add backwards-compatibility hacks for removed code
- ❌ Don't use `any` type in TypeScript without strong justification
- ❌ Don't commit commented-out code

#### Tool Usage Best Practices
1. **Use specialized tools** - Prefer Read/Edit/Write over bash commands for file operations
2. **Parallel tool calls** - Run independent operations in parallel when possible
3. **Task tool for exploration** - Use Task/Explore agent for codebase exploration
4. **Grep for code search** - Use Grep tool instead of bash grep commands
5. **Todo list management** - Use TodoWrite to track complex multi-step tasks

#### Project-Specific Notes
<!-- Add any project-specific guidelines here -->
*To be filled: Add specific patterns, anti-patterns, or conventions unique to this project*

---

## Additional Resources

### Documentation Links
- [Main README](./README.md)
- [API Documentation](./docs/api.md) *(if applicable)*
- [Architecture Decision Records](./docs/adr/) *(if applicable)*
- [Contributing Guidelines](./CONTRIBUTING.md) *(if applicable)*

### External Resources
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)

---

## Maintaining This Document

This document should be updated whenever:
- Project structure changes significantly
- New conventions or patterns are established
- Development workflow evolves
- New tools or dependencies are added
- Common issues are discovered and solved

**Last Updated:** 2026-01-18
**Maintained By:** Project Team & AI Assistants

---

## Quick Reference

### Essential Commands
```bash
# Development
npm install                # Install dependencies
npm run dev               # Start development server
npm test                  # Run tests
npm run lint              # Run linter
npm run build             # Build for production

# Git
git checkout -b <branch>  # Create new branch
git status                # Check status
git add .                 # Stage all changes
git commit -m "message"   # Commit changes
git push -u origin <br>   # Push to remote

# Troubleshooting
rm -rf node_modules       # Clear dependencies
npm cache clean --force   # Clear npm cache
npm install               # Reinstall dependencies
```

### File Locations Cheat Sheet
| What | Where |
|------|-------|
| Source code | `/src` |
| Tests | `/tests` |
| Configuration | Root directory (`.json`, `.config.js` files) |
| Documentation | `/docs` or root `.md` files |
| Build output | `/dist` or `/build` |
| Static assets | `/public` or `/assets` |

---

## Questions?

If you're an AI assistant with questions about this codebase:
1. Check this document first
2. Review the README.md
3. Explore the codebase structure
4. Ask the user for clarification when needed

If you're a developer:
1. Check the README.md for general information
2. Review inline code comments
3. Ask team members or check team documentation
4. Update this document when you discover new patterns or conventions
