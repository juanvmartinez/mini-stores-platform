# Backend

GraphQL API built with Go.

## Responsibilities
- Store, product, and order management
- Business logic
- Data persistence
- Caching layer

## Structure
- `cmd/api`: Application entrypoint
- `internal`: Domain logic separated by feature
- `graph`: GraphQL schema and resolvers
- `db`: Database migrations

## Notes
The backend follows a domain-oriented structure to keep business logic isolated and testable.
