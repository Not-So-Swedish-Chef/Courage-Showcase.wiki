# Back-End Style Guide

This section outlines coding standards for the C# back-end.

---

## Code Structure
- Follow the **Clean Architecture** pattern:
  ```
  src/
    controllers/
    services/
    repositories/
    models/
  ```

---

## Naming Conventions
- Use `PascalCase` for class names, `camelCase` for methods, and `snake_case` for variables.
- Prefix interfaces with `I` (e.g., `IUserService`).

---

## Error Handling
- Use `try-catch` blocks for error handling.
- Log errors using Serilog.

---

## Testing
- Use JUnit for unit testing.
- Mock dependencies with Moq.