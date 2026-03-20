# Security Skills
Activate when user says auth, login, token, password, permission, role, OWASP, encrypt, secret, JWT, session. Note this skill overrides any conflicting pattern from other skills.

## Hard stops
- Never store plaintext passwords, always use bcrypt or argon2 with a cost of 12 minimum.
- Never return a hashedPassword or any credential in a response.
- Never hardcode secrets, always use process.env.
- Never commit .env files, only commit .env.example.
- Never disable CORS outside localhost.
- Never use eval or exec with user input.
- Never log passwords, tokens, or full PII.
- Never expose stack traces in responses.
- Never bypass auth middleware.
- Never store JWT in localStorage, always use httpOnly cookies.

## Authentication rules
- Perform an auth check as the first operation in every protected handler.
- Perform a role check immediately after auth.
- Access tokens must have a 15 minutes maximum lifespan.
- Refresh tokens must be stored in the DB for revocation.
- Store tokens in httpOnly secure sameSite cookies, never in the response body.
- Scope the refresh cookie to the refresh endpoint path only.
- Implement account lockout after 5 failed attempts for 30 minutes.
- Always check the lockout status before comparing a password.

## Password rules
- Apply a minimum bcrypt cost of 12.
- Never use plain string equality for password comparison.
- Never return a hashed password in a response or log.
- Password reset tokens must be single use and expire in 1 hour.

## OWASP Top 10
| Risk Name | One Rule |
| --- | --- |
| Broken Access Control | Always enforce role checks after auth |
| Cryptographic Failures | Never store passwords in plaintext |
| Injection | Always use parameterized queries |
| Insecure Design | Enforce secure defaults by design |
| Security Misconfiguration | Never expose stack traces |
| Vulnerable Components | Regularly audit dependencies |
| Identification Failures | Enforce account lockout measures |
| Integrity Failures | Verify all incoming webhook signatures |
| Monitoring Failures | Log all significant security events |
| SSRF | Validate and sanitize all external URLs |

## Required HTTP security headers
| Header Name | Required Value |
| --- | --- |
| X-Content-Type-Options | nosniff |
| X-Frame-Options | DENY |
| Strict-Transport-Security | max-age=31536000; includeSubDomains |
| Referrer-Policy | strict-origin-when-cross-origin |
| Permissions-Policy | geolocation=(), microphone=(), camera=() |
| Content-Security-Policy | default-src 'self' |

## PII rules
- Any field that identifies a person counts as PII.
- PII must be masked in logs, such as us***@domain.com.
- PII must be masked before storing in audit logs.
- PII must never appear in full in any log or error.
- PII is only returned to users with explicit permission.

## Data isolation rule
- Every query on tenant data must include an organizationId filter, as a query without it on a multi-tenant table is a critical security bug.

## Webhook security rule
- All incoming webhooks must have their signature verified before processing, and never process an unverified payload.

## Secrets management
- Place all secrets in environment variables.
- Use a secrets manager in production.
- Rotate secrets regularly.
- Never log any environment variable value.
