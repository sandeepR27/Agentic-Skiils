# Database Skills
Activate when user says schema, migration, query, model, table, index, seed, Prisma, Drizzle

## Hard rules
- Never auto apply migrations, always generate a file for human review first.
- Never hard delete, always use soft delete with a deletedAt field.
- Always scope to tenant and include an organizationId on every query.
- Use parameterized queries only, never string concatenation.
- Never SELECT star, always specify the exact fields.
- Make no schema changes without a migration file.

## Dos for schema design
- Every table must have an id, createdAt, updatedAt, and deletedAt.
- Add an organizationId foreign key on every tenant table.
- Mark PII fields with a comment.
- Use enums for fixed value sets.
- Enforce database level uniqueness constraints, not just app level.
- Add indexes on all foreign keys, organizationId, deletedAt, and WHERE clause fields.

## Dos for queries
- Always filter using deletedAt is null.
- Use select to return only needed fields and never return a hashedPassword.
- Implement a maximum page size of 100.
- Use transactions for multi-table operations.

## Dos for migrations
- Keep one migration per logical change.
- Give migrations descriptive names containing the date.
- Ensure every NOT NULL column needs a default.
- Write a rollback plan as a comment.
- Test against production data shape before applying.

## Don'ts
- Never use unsafe raw query methods.
- Never DROP without a backup strategy.
- Never create a NOT NULL column without a default.
- Never migrate dev on production.
- Never expose ORM errors in the API.
- Never return a hashedPassword or any credential from any repository.

## Migration workflow
1. Edit schema.
2. Generate file do not apply.
3. Review SQL.
4. Apply to dev.
5. Apply to staging after approval.
6. Apply to production via CI/CD only, never manually.

## Index strategy
- Always add indexes on foreign keys.
- Always add indexes on organizationId.
- Always add indexes on deletedAt.
- Always add indexes on fields frequently used in WHERE clauses.

## Audit log rule
- Every mutation must produce an audit log with who did it, what happened, which tenant it affected, the before and after state with PII masked, and a masked IP address.
