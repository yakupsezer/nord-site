# Project memory

## Product intent & audience

- Website includes a public contact form whose server function delivers notifications to a Google Chat webhook.
- User receives clear, structured security/status reports in tables and bullet lists; values plain-language explanations of technical findings.

## Brand personality & voice

- Prefers precise "what changed / what was not changed" summaries; appreciates practical test instructions.

## Visual design & UX direction

- Logo existed as of ~9 Oct 2026 (user asked about it); no other visual details inferred yet.

## Decisions, constraints & rationale

- All secrets kept out of source code; code references secrets by name only.
- Contact form server function now reads the webhook from the server secret `GOOGLE_CHAT_WEBHOOK_URL` (deployed). No fallback to the old database entry. The database entry is retained for now (not deleted, pending user decision).
- Delivery-failure logging is limited to the Chat HTTP status code only; the webhook URL/token, Chat response body, connection-error details, and unexpected-error details are never logged (they could contain the URL).
- Missing secret → visitor sees a "could not send" error; attempt recorded as failed.
- Public/anon key on published pages is intentional (visitor-level access); full-access key is server-side only.
- Database secret store was previously empty; database tables record no timestamps for secret saves. Secret last-updated dates are not retrievable via available lookups; GitHub secret not visible from the app side.

## Open questions & assumptions

- Chat history before ~9 Oct 2026 was not visible; credentials pasted then are unknown.
- Has the old Google Chat webhook been deleted/revoked on the Google side?
- Rotation of the current webhook was recommended since it appeared in chat history — superseded by migration to the server secret, but old-credential status still unconfirmed.
- Real end-to-end Chat delivery not yet confirmed (no live form submission was sent during the change).
- Database webhook entry deletion is deferred until user confirms the new path works.