# Email and Notification Infrastructure

## Purpose

The club's email sender should be a small reusable notification capability for applications such as membership, events, and volunteer workflows. It is not a homemade email provider.

## First version scope

A reasonable initial service may include:
- One authenticated server-side send endpoint or module.
- A small set of approved, named, version-controlled templates.
- An allowlist of template identifiers.
- Recipient and payload validation.
- Per-caller authentication and rate limits.
- Idempotency protection for retryable requests that could otherwise send duplicates.
- Minimal send logs with request ID, template, recipient reference where appropriate, provider message ID, timestamp, and status.
- Bounded retry behavior and provider error handling.
- Documented steps for adding or updating templates.

Do not build a template editor, multi-provider failover, analytics suite, queue system, or complex campaign tooling until actual needs and volume justify them.

## Transport selection: API preferred, SMTP is an option

Prefer an email provider's official API when it is affordable and straightforward. If budget is constrained or an existing approved mail provider offers an appropriate relay, authenticated SMTP can be a valid alternative.

SMTP is a protocol, not a free email service. Use a reputable provider's authenticated relay. Do not self-host a public SMTP server simply to avoid provider fees; IP reputation, abuse handling, deliverability, DNS, and ongoing maintenance are substantial responsibilities.

Before selecting SMTP:
- Confirm the provider's terms explicitly allow the intended transactional/application use.
- Check message quotas, daily/hourly rate limits, recipient limits, attachment limits, pricing, and account suspension rules.
- Confirm SMTP submission is enabled for the specific account. Do not assume a personal, school, Gmail, Outlook, or Microsoft 365 mailbox allows application SMTP. Provider policies and authentication requirements change.
- Use the provider's current TLS and authentication method. Do not disable certificate verification or hard-code credentials to make a connection work.
- Store host, port, username, and password in server-side environment variables or a secret manager. Never expose them in browser code, source control, logs, or chat.
- Configure SPF, DKIM, and DMARC for the sending domain as supported or required by the provider.
- Verify the sender identity and test deliverability before production.
- Handle bounces, complaints, rejects, and throttling. Respect consent and recipient expectations.

A contributor's personal mailbox must not become permanent production bulk or transactional infrastructure. For a low-volume pilot, use only an approved account/provider whose terms permit the use, with a documented owner and handover path.

## Provider options

Amazon SES is an option when an approved AWS account is available and account verification, sandbox/production access, DNS, quotas, event feedback, and pricing are understood. Other reputable transactional email providers may also be appropriate. Verify current policies and pricing directly with the provider; do not rely on stale assumptions.

If neither an approved API nor an approved SMTP relay is available, keep production sending disabled or use a development email sink until an approved path exists. Do not route production email through a student's personal account as a workaround.

## Status accuracy

An accepted API request does not prove a message was delivered or read. Represent states accurately, for example `requested`, `accepted_by_provider`, `delivered`, `bounced`, or `failed`, depending on provider events. Never claim delivered without a delivery event.

## Security and reliability

- Authenticate callers; do not expose an unauthenticated email relay.
- Restrict recipients and templates to the business purpose.
- Validate content and prevent header injection.
- Apply rate and abuse controls.
- Use idempotency to prevent accidental duplicate sends.
- Avoid logging full message bodies or unnecessary personal data.
- Use bounded retries only for transient failures.
- Track provider message IDs and correlate events safely.
