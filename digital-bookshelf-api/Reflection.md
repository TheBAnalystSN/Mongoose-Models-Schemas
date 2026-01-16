## Reflection

### Why is it beneficial to separate your routes, models, and database connection into different directories?

Separating concerns makes the project easier to read, maintain, and scale. Each file has a clear responsibility, which reduces confusion and makes debugging easier as the application grows.

### What is the difference between PUT and PATCH HTTP methods?

PUT is typically used to update an entire resource, while PATCH is meant for partial updates. The PUT /:id endpoint in this project behaves more like PATCH since it allows partial updates using req.body.

### In the DELETE route, what is a good practice for the response sent back to the client?

A simple success message is a good practice because it confirms the action without sending unnecessary data. This keeps responses lightweight and avoids exposing deleted records.
