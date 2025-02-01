# Server Style Guide

This section provides coding standards for the Node.js/Express server with MongoDB.

---

## Folder Structure
```
src/
  routes/
  controllers/
  models/
  middlewares/
  utils/
```

---

## Database Rules
- Use `snake_case` for MongoDB collection names.
- Define schemas using Mongoose.

---

## Error Handling
- Use a centralized error-handling middleware.
- Return consistent error responses:
  ```
  {
    "error": true,
    "message": "Error description"
  }
  ```

---

## Security
- Sanitize inputs to prevent NoSQL injection.
- Use environment variables for sensitive data.