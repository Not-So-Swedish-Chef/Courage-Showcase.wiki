# Front-End Style Guide

This section provides coding standards for both Ionic Angular and Ionic React.

---

## Shared Rules
- **Linting**: Use ESLint with Prettier for consistent formatting.
- **Folder Structure**:
  ```
  src/
    components/
    pages/
    services/
    utils/
  ```
- **Styling**:
  - Use SCSS for Angular and CSS modules or styled-components for React.
  - Follow Ionic's CSS utility classes for consistent UI.

---

## Ionic Angular
- **Component Naming**: Use `PascalCase` (e.g., `UserProfileComponent`).
- **TypeScript**:
  - Use `strict` mode in `tsconfig.json`.
  - Prefer `const` and `let` over `var`.

---

## Ionic React
- **Component Naming**: Use `PascalCase` (e.g., `UserProfile`).
- **React-Specific Rules**:
  - Use functional components with hooks.
  - Validate props using `PropTypes` or TypeScript.