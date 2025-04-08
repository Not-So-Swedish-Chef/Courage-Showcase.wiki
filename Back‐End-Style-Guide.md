# Back-End Style Guide

This section outlines coding standards for the C# back-end.

---

## Code Structure
- Follow the **Clean Architecture** pattern:
  ```
  src/
    controllers/   // API endpoints
    services/        // Business logic
    repositories/    // Data access layer
    models/          // Entity and DTO definitions
  ```

---
## Authentication & Authorization

- Use **JWT authentication** for stateless API access.
- Configure authentication in `Program.cs` using `AddAuthentication()` and `AddJwtBearer()`.
- Protect routes using `[Authorize]`.
- Extract claims with:
  ```csharp
  var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;

--- 

## Error Handling
- Use `try-catch` blocks for error handling.
- Log errors using ILogger.

---

## DTOs and Models

- Keep entity models in `models/`.
- Use DTOs for API input/output.
- Always validate input in the controller or service layer.

---

## Services

- Encapsulate all business logic in services.
- Services should not access `HttpContext`.
- Inject services into controllers for decoupling and testing.

---

## Repositories

- Use interfaces to abstract DB operations.
- Implement repositories using **EF Core**.
- Keep repository methods small and reusable.

---

## Testing
- Use xUnit for unit testing.
- Mock dependencies with Moq.