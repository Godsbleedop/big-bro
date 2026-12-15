# Project Memory

## Purpose
Centralized knowledge base for project decisions, patterns, and context that should persist across team changes.

## Decision Log

### Major Decisions
- **Date**: [Date of decision]
- **Decision**: [What was decided]
- **Rationale**: [Why this direction was chosen]
- **Alternatives considered**: [Other options and why they were rejected]
- **Status**: [Active/Deprecated/Completed]

### Pattern Adoptions
- **Component library**: [Name and version]
- **State management**: [Approach and reasons]
- **API design**: [Conventions followed]
- **Testing strategy**: [Framework and coverage goals]

## Architecture Overview

### System Design
- **High-level architecture**: [Description of system components]
- **Data flow**: [How data moves through the system]
- **Key dependencies**: [External services and libraries]
- **Deployment environment**: [Staging, production configs]

### Directory Structure
```
src/
  components/     # Reusable UI components
  pages/          # Page-level components
  hooks/          # Custom React hooks
  lib/            # Utility functions and helpers
  styles/         # Global styles and themes
  types/          # Type definitions
  utils/          # General utilities
```

## Common Patterns

### State Management
- Global state: [Context API, Redux, or similar]
- Local state: [useState, useReducer patterns]
- Async data fetching: [Query clients, custom hooks]

### Styling Approach
- CSS modules / scoped styles
- Design tokens usage
- Responsive breakpoint strategy

### Error Handling
- Global error boundaries
- Error reporting to monitoring
- User-friendly error messages

## TODO / Known Issues

### Pending Decisions
- [ ] Authentication strategy for v2
- [ ] Database migration plan
- [ ] Performance optimization targets

### Known Limitations
- [ ] Edge case in user onboarding flow
- [ ] Browser compatibility notes
- [ ] Performance considerations on mobile

## Contributing to This Memory

1. **Review before starting** new feature - check if decision is already documented
2. **Add decisions** promptly after team discussions
3. **Update status** when decisions change
4. **Link to related docs** (PRs, issues, design files)
5. **Keep it current** - archive or depracate outdated information