# Implementation Workflow

## Purpose
Standardizes the process for implementing features, fixes, and improvements across the project.

## Branch Strategy

### Main Branch
- `main` contains stable, production-ready code
- Direct commits to `main` are prohibited
- Releases are tagged from `main`

### Feature Branches
- Created from `main` for each new feature or bug fix
- Named with descriptive prefix: `feature/`, `fix/`, or `hotfix/`
- Short-lived (deleted after merge)

### Pull Request Process

1. **Create branch** from latest `main`
2. **Implement changes** with clear commit messages
3. **Push branch** to remote repository
4. **Open Pull Request** against `main`
5. **Assign reviewers** (minimum 2 approvals)
6. **Address feedback** and update commits
7. **Run required checks** (tests, linting, builds)
8. **Merge** after approvals and checks pass

## Commit Message Convention

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semi-colons, etc.
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests or correcting existing tests
- `chore`: Updating build tasks, package manager configs, etc.

### Example
```
feat(auth): implement login with Google OAuth

- Add Google OAuth strategy to authentication module
- Update user model to store Google ID
- Create login endpoint with proper error handling

Closes #123
```

## Code Quality Standards

### Testing
- **Unit tests**: Required for all new functionality
- **Integration tests**: Critical user flows must be covered
- **Test coverage**: Maintain above 80% for new code
- Run `npm test` before opening PR

### Linting
- Run `npm run lint` to check code style
- Fix all warnings and errors
- Pre-commit hooks enforce linting

### Type Checking
- Run `npm run typecheck` for TypeScript projects
- Fix all type errors before merge
- No `any` types unless documented

### Documentation
- Update README if API or workflow changes
- Add JSDoc comments for public functions
- Update this workflow if process changes

## Review Checklist

### Code Quality
- [ ] Follows project style guidelines
- [ ] No console.log statements (use proper logging)
- [ ] Error handling is appropriate
- [ ] Edge cases are considered

### Testing
- [ ] Unit tests written and passing
- [ ] Integration tests cover key scenarios
- [ ] No new linting errors

### Documentation
- [ ] Code comments where needed
- [ ] User-facing changes documented
- [ ] This workflow updated if process changed

## Release Process

1. **Branch off** `main` for release: `release/x.x.x`
2. **Freeze** feature development
3. **Run full test suite**
4. **Update version** in package.json/changelog
5. **Deploy to staging** for final verification
6. **Merge release branch** to `main`
7. **Tag release** and deploy to production

## Emergency Hotfixes

1. Create `hotfix/` branch from current `main`
2. Implement fix with minimal changes
3. PR against `main` with "hotfix" label
4. After merge, delete hotfix branch
5. Tag new version and deploy