# UI and UX Guidelines

## Design for the actual user and task

Before choosing visual styling, understand who uses the interface, what they are trying to accomplish, their context, and what happens when they make a mistake. Visual novelty is not a substitute for clarity.

## Design process

1. Define target users, primary tasks, content hierarchy, and key states.
2. Establish a coherent visual direction before building many pages.
3. Define typography, spacing, colors, layout rules, interaction patterns, and component behavior.
4. Design responsive layouts intentionally rather than shrinking a desktop screen.
5. Include loading, empty, success, error, disabled, and permission-denied states.
6. Verify the actual implementation in a browser at representative viewport sizes.
7. Review accessibility, performance, and usability before calling the interface complete.

## Interface quality requirements

- Use semantic HTML and accessible names for controls.
- Maintain a consistent type scale, spacing system, and color roles.
- Make primary actions visually clear and avoid competing calls to action.
- Provide clear form labels, instructions, validation, and error recovery.
- Preserve keyboard access, focus visibility, and sensible reading order.
- Use motion purposefully; respect reduced-motion preferences.
- Avoid decorative gradients, animation, imagery, or effects that harm readability or performance.
- Do not use placeholder content or fake metrics in a production interface.
- Make responsive behavior and mobile interaction part of the design, not a late patch.

## Frontend performance

Prefer server rendering where appropriate, optimize images, limit unnecessary client-side JavaScript, avoid excessive component libraries, and measure before introducing complex performance techniques. See the Vercel React Best Practices supporting skill when available and relevant.

## Supporting design skills

For new interfaces, consider `frontend-design` or UI/UX Pro Max as a primary design-planning aid. They overlap, so do not combine them mechanically. Use Vercel Web Design Guidelines as a follow-up audit where available. See `13-agent-skills-catalog.md` for selection rules and safety checks.

## Review checklist

- Can a new user understand what the page is for?
- Is the most important task obvious?
- Are headings, labels, and buttons descriptive?
- Are empty, error, loading, and success states designed?
- Does it work with keyboard and touch?
- Is text readable and contrast sufficient?
- Does it work at narrow and wide viewports?
- Are images optimized and meaningful?
- Is motion purposeful and non-blocking?
- Does the implementation match the product requirements rather than a design trend?
