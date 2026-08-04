# Coding Standards

## 1. Airbnb JavaScript Style Guide (Recommended)

### Purpose

Maintain a consistent coding style for JavaScript and Node.js development.

### Key Rules

- Use `const` by default; use `let` only when reassignment is needed.
- Never use `var`.
- Use `camelCase` for variables and functions.
- Use `PascalCase` for classes and React components.
- Use meaningful variable and function names.
- Keep functions small and focused.
- Use proper error handling with `try...catch`.
- Organize code into reusable modules.

### Advantages

- One of the most widely adopted JavaScript coding standards.
- Produces clean, readable, and maintainable code.
- Well supported by ESLint.

### Disadvantages

- Requires team members to follow the same conventions consistently.

### Why it is suitable for NSU Companion

The project's backend is based on Node.js, making the Airbnb JavaScript Style Guide a natural and widely accepted choice.

---

## 2. Project Structure (Feature-First)

Matches the project's multi-feature split — each team member works almost entirely inside their own `features/` folder, which keeps merge conflicts low.

### Backend Structure

```text
backend/
└── src/
    ├── features/
    │   ├── auth/
    │   ├── menu/
    │   ├── orders/
    │   ├── payments/
    │   ├── notifications/
    │   └── analytics/
    └── shared/
        ├── middleware/
        ├── utils/
        └── db config/
```

### Frontend Structure

```text
frontend/
└── src/
    ├── features/
    │   ├── auth/
    │   ├── menu/
    │   ├── cart/
    │   ├── orders/
    │   ├── vendor-dashboard/
    │   └── admin/
    └── components/
        ├── Button
        ├── Modal
        └── Shared UI Components
```

---

## 3. ESLint + Prettier

### Purpose

Automatically enforce coding standards and maintain consistent formatting.

### Usage

- Detect coding errors.
- Format JavaScript code automatically.
- Enforce the Airbnb Style Guide.
- Integrate with VS Code and GitHub.

### Advantages

- Automatic code formatting.
- Detects bugs before execution.
- Keeps code consistent across all developers.
- Saves time during code reviews.

### Disadvantages

- Requires initial configuration.
- Team members should use the same configuration file.

### Why it is suitable for NSU Companion

With multiple developers working on the project, ESLint and Prettier help ensure that all code follows the same style and quality standards.

---

# Summary

| Category | Recommended Tool / Standard | Reason |
|----------|------------------------------|--------|
| Project Documentation | GitHub Wiki | Centralized, version-controlled documentation for the whole project |
| API Documentation | Swagger (OpenAPI) | Interactive documentation and testing of Node.js REST APIs |
| Coding Standard | Airbnb JavaScript Style Guide | Industry-standard conventions for JavaScript/Node.js projects |
| Code Formatting & Quality | ESLint + Prettier | Automatic linting, formatting, and consistent code quality |
