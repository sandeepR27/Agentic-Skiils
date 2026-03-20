# Backend Skills
Activate when user says API, endpoint, route, controller, service, handler, middleware, REST

## Architecture contract
Request → Rate Limiter → Auth → Role Check → Validator → Controller → Service → Repository → Database

| Layer | Where it lives | One Rule |
| --- | --- | --- |
| Rate Limiter | API Gateway | Rate limit all public endpoints |
| Auth | Middleware | Require auth as first line of protected handlers |
| Role Check | Middleware | Require role immediately after auth |
| Validator | Middleware | Validate all inputs before processing |
| Controller | App Route | Controllers must be under 20 lines |
| Service | Business logic | All business logic must be in the service layer only |
| Repository | Data Access | Use parameterized queries only |
| Database | Data Store | OrganizationId filter on every tenant query |

## Dos
- Keep controllers under 20 lines.
- Require auth as the first line of every protected handler.
- Require role immediately after auth.
- Map all responses to DTOs, never return raw DB records.
- Place all business logic in the service layer only.
- Throw a typed AppError, never a raw Error.
- Services must not know about HTTP, so no req, res, or status codes.
- Use parameterized queries only in repositories.
- Add an organizationId filter on every tenant query.
- Paginate all list endpoints with a maximum of 100 items.
- Use structured logging, never console.log.
- Rate limit all public endpoints.

## Don'ts
- Never write DB queries in controllers or services.
- Never expose raw DB error messages to the client.
- Never include stack traces in responses.
- Never use the any type.
- Never bypass the auth middleware.
- Never catch an error and do nothing.
- Never return unbounded lists.

## Standard response shapes
Success shape has a data object with the requested payload.
List shape has a data array and a meta object with page and total count.
Error shape has an error object containing a code and a message.
Errors must never include a stack trace, the query, SQL syntax, or internal details.

## Testing requirements
| Layer | Coverage Target | Test Type |
| --- | --- | --- |
| Services | 90% | Unit |
| Controllers | 80% | Integration |
| Auth Flows | 100% | E2E |
