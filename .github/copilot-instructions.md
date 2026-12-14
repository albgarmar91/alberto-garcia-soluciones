# Core Rules & Best Practices

- Prefer self-explanatory code over comments. Add a comment only for a justified case (a non-obvious constraint, a workaround, or a reason that is not visible from the code itself).
- Do not use it as an implicit lambda parameter; use explicit, readable names (never it.something).
- Always declare imports in the imports section, never use fully qualified class names inline in the code.
- Never use wildcard imports (`*`); add one explicit import per class or member used in the file.
- Follow existing project conventions and lint rules.
- Keep changes minimal, avoid breaking the build, and never commit secrets.
- Apply SOLID principles: keep classes and functions small with a single responsibility, and depend on abstractions (interfaces or contracts) rather than concrete implementations across module boundaries.
- Use descriptive, readable names for methods, variables, and classes. Avoid abbreviations and single-letter names, except conventional loop indices.
- Whenever a pull request is merged, delete its source branch from GitHub and locally unless the user explicitly requests to keep it.
