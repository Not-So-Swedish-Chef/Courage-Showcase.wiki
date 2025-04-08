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

---

## Dependency Injection

- Register services, repositories, and DbContext in `Program.cs`.
- Use:
  - `Scoped` for services and repositories.
  - `Singleton` for stateless helpers.

---

## Configuration

- Store sensitive data (like JWT secrets) in `appsettings.json` or environment variables.
- Use `IConfiguration` with strongly typed objects.

---

## Database

- Use **EF Core** for ORM.
- Define relationships in `OnModelCreating()` in `ApplicationDbContext`.
- Use migrations to manage schema:

```bash
dotnet ef migrations add <MigrationName>
dotnet ef database update
```

---

## API Conventions

- Follow RESTful patterns:

```
GET    /api/users/{id}
POST   /api/events
PUT    /api/users/{id}
DELETE /api/events/{id}
```

- Use appropriate HTTP status codes: `200`, `201`, `400`, `401`, `404`, `500`.
- Document routes with **Swagger**.

---

## Security

- Validate all JWTs on every request.
- Sanitize all input.
- Never return sensitive data in responses.

---

## Tools & Libraries

- ✅ EF Core  
- ✅ Swagger / Swashbuckle  
- ✅ xUnit  
- ✅ Moq  
- ✅ AutoMapper
---