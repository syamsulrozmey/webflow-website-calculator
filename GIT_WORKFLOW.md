# Git Workflow

This project uses **Trunk-Based Development** for version control.

## Branch Structure

- **`main`** - Production-ready code. Always deployable.
- **`develop`** - Integration branch for features before merging to main.
- **feature branches** - Individual feature work (e.g., `feature/calculate-api`, `feature/ui-questionnaire`)

## Workflow

### 1. Creating a Feature

```bash
git checkout develop
git pull origin develop
git checkout -b feature/[feature-name]
```

### 2. Working on Feature

```bash
# Make your changes
git add .
git commit -m "Description of changes"
git push origin feature/[feature-name]
```

### 3. Merging to Develop

- Create a Pull Request from `feature/[feature-name]` to `develop`
- PR must pass CI/CD checks
- PR requires at least 1 approval
- Merge using "Squash and Merge"
- Delete feature branch after merge

### 4. Releasing to Main

When `develop` is ready for production:

```bash
git checkout main
git merge develop --no-ff
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin main --tags
```

### 5. Hotfixes

For urgent production fixes:

```bash
git checkout main
git checkout -b hotfix/[issue-name]
# Fix the issue
git checkout main
git merge hotfix/[issue-name]
git checkout develop
git merge hotfix/[issue-name]
git branch -d hotfix/[issue-name]
```

## Commit Message Convention

```
type: Brief description (50 chars or less)

Optional detailed description after blank line

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Formatting changes
- refactor: Code refactoring
- test: Adding tests
- chore: Maintenance tasks
```

## Pre-commit Requirements

Before committing:
- ✓ Code passes `npm run lint`
- ✓ Code is formatted with Prettier (`npm run format`)
- ✓ TypeScript compiles without errors (`npm run type-check`)

## CI/CD

GitHub Actions automatically:
- Runs tests on pull requests
- Checks code formatting and linting
- Deploys `main` branch to production

## Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Tests pass locally
- [ ] Manual testing completed

## Screenshots (if applicable)
Add screenshots of UI changes

## Checklist
- [ ] Self-review completed
- [ ] Code follows style guidelines
- [ ] No console.log statements
- [ ] New tests added (if applicable)
```

## Collaborating

1. Keep branches up to date with `develop`
2. Pull frequently to avoid conflicts
3. Commit often with clear messages
4. Push your branch regularly
5. Communicate on PRs with team
6. Review others' code promptly
