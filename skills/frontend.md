# Frontend Skills
Activate when user says component, page, UI, React, Next.js, Tailwind, hook, layout, form

## Architecture rules
- App Router only.
- Server Components by default.
- Use client components only when needed.
- Follow the component colocation pattern.
- Maintain a strict split between ui and features directories.
- No business logic in components.

## Dos
- Write a TypeScript interface for every props.
- Keep components under 150 lines.
- Use react-hook-form and zod for all forms, never use useState per field.
- Validate on both client and server.
- Show field level errors with aria-describedby.
- Disable the submit button while submitting.
- Use SWR or TanStack Query for client fetching, never use useEffect.
- Always handle loading, error, and empty states.
- Use Tailwind only, no inline styles.
- Build for mobile first responsive design.
- Use semantic HTML tags like nav, main, button, never a div with onClick.
- Provide meaningful alt text on images.
- Include a label on every form input.

## Don'ts
- Never use the any type in props.
- Never make API calls directly in a component.
- Never use localStorage in a Server Component.
- Never use useEffect for fetching.
- Never use inline styles for static values.
- Never use an a tag for internal links, use Next.js Link instead.
- Never use an img tag, use Next.js Image instead.
- Never store tokens or PII in state or localStorage.

## Testing requirements
| Component Type | Test Type | Minimum Coverage |
| --- | --- | --- |
| UI components | Unit | 100% |
| Feature components | Integration | 80% |
| Custom hooks | Unit | 90% |
| Page routes | E2E | Happy path |
