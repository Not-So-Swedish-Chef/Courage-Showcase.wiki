# General Guidelines

This section outlines the general coding principles and practices that apply to all parts of the project.

---

## Formatting Rules
- **Indentation**: Use 2 spaces for HTML/CSS code and 4 spaces for remaining code.
- **Line Length**: Limit lines to 120 characters.
- **File Naming**:
  - Use `PascalCase` for class and component files (e.g., `UserProfile.tsx`).
  - Use `kebab-case` for utility files (e.g., `data-parser.js`).
- **Commenting**:
  - Use comments to explain *why* something is done, not *what* the code does.
  - For multi-line comments, use:
    ```
    /**
     * This is a multi-line comment.
     */
    ```

---

## Version Control
- **Branching Strategy**: Follow Git Flow.
- **Commit Messages**:
  - Use the format: `[Type]: Short description`.
  - Example types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

---

## Testing
- Write unit tests for all critical functionality.
- Use Jest for front-end, xUnit for back-end, and Mocha for server-side testing.
- Aim for at least 80% test coverage.