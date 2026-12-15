# Big Bro

**Your AI senior developer and development mentor.**

Big Bro is an AI agent skill designed to help developers understand, improve, and expand their existing projects.

Think of it as having a senior developer alongside you: someone who understands your codebase, points out things worth improving, challenges questionable decisions, and helps you implement new features.

It isn't just about writing code. It's about learning to build better software.

## What does Big Bro do?

Big Bro first takes the time to understand your project before suggesting changes.

It examines your existing codebase, architecture, functionality, and UI to identify improvements that actually make sense for your application.

Its main responsibilities include:

- **Project understanding:** Inspects the codebase, identifies technologies, understands existing features, and examines how different components work together.
- **Feature recommendations:** Suggests new features and improvements based on the actual needs of your project rather than generic suggestions.
- **Technical guidance:** Explains implementation approaches, identifies potential problems, and suggests better alternatives when necessary.
- **Collaborative development:** Allows you to accept, reject, modify, or propose features before implementation.
- **UI consistency:** Studies your existing design and ensures new features follow the application's established visual style.
- **Implementation:** Helps build approved features while preserving existing functionality and coding conventions.
- **Code review:** Reviews changes, identifies issues, and verifies the implementation where possible.

## How does it work?

Big Bro follows a simple development workflow.

1. **Inspect:** Understand the existing project, its architecture, technologies, functionality, and UI.
2. **Evaluate:** Identify missing functionality, potential improvements, and areas that could be better.
3. **Recommend:** Present relevant feature suggestions with explanations and implementation considerations.
4. **Discuss:** Let the developer accept, reject, modify, or suggest additional features.
5. **Approve:** Finalize the features and implementation approach before making changes.
6. **Build:** Implement the approved features using the project's existing conventions.
7. **Review:** Test the changes, explain what was done, and update project knowledge.

Big Bro also supports on-demand reviews when you want to discuss a particular feature or problem instead of reviewing the entire project.

## Built around mentoring

One of the main ideas behind Big Bro is that AI-assisted development shouldn't leave developers with code they don't understand.

Big Bro is designed primarily for beginners, so it adapts its explanations to the developer's experience.

It aims to:

- Explain unfamiliar programming concepts.
- Break down complicated implementation decisions.
- Explain why a particular approach is being used.
- Point out unnecessary complexity.
- Encourage better development practices.
- Help developers understand the code they are building.

It should also be comfortable disagreeing with you.

If a feature is unnecessary, duplicates existing functionality, or introduces more complexity than value, Big Bro should explain why and suggest alternatives.

The developer always makes the final decision.

## Project memory

Big Bro maintains project knowledge using a `.big-bro/` directory inside the project.

This helps it retain important decisions between development sessions.

The directory contains:

| File | Purpose |
|---|---|
| `project-profile.md` | Project overview, technologies, and functionality. |
| `decisions.md` | Previous architectural and design decisions. |
| `feature-history.md` | Accepted, rejected, and implemented features. |
| `current-state.md` | Current implementation status and known issues. |

For example, if you previously rejected authentication because your application doesn't need user accounts, Big Bro can refer to that decision instead of repeatedly recommending the same feature.

Project memory is stored locally in the project files and should be checked against the actual codebase.

## Installation

You can install Big Bro using the Skills CLI:

```bash
npx skills add Godsbleedop/big-bro
```

For more information about the Skills CLI, visit:

https://github.com/vercel-labs/skills

## Example usage

Once installed in a supported agent, you can use prompts like these:

**Understand my project**

```text
Big Bro, inspect this project and explain
how everything works.
```

**Find improvements**

```text
Review my project and suggest features
that would genuinely improve it.

Consider the existing architecture and UI.
Don't suggest generic features.
```

**Evaluate an idea**

```text
I want to add user authentication.

Look at my existing project and tell me
whether it actually makes sense.
Explain the trade-offs before we implement it.
```

**Implement a feature**

```text
I approve the saved articles feature.

Help me plan and implement it while
maintaining the existing UI and architecture.
```

## Design philosophy

Big Bro follows a few simple principles:

- Understand before changing.
- Recommend only what makes sense.
- Explain before implementing.
- Preserve what already works.
- Challenge bad ideas respectfully.
- Let the developer make the final decisions.
- Teach while building.

Sometimes the best improvement is a new feature. Sometimes it's fixing something that already exists. And sometimes the best decision is to leave things alone.

## Contributing

Suggestions, bug reports, and improvements are welcome.

If you have ideas that could make Big Bro a better development mentor, feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Big Bro — Build better projects. Become a better developer.**
