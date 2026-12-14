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
- Contact form server function reads the webhook solely from the server secret `GOOGLE_CHAT_WEBHOOK_URL` (deployed, live-tested successfully). No fallback to any other source.
- Old database entry holding the previous webhook has been deleted; its value was never printed. Settings table is now empty; submission log table retained untouched.
- Site was not republished for this change (user requested no publish).
- Delivery-failure logging is limited to the Chat HTTP status code only; webhook URL/token, Chat response body, connection-error details, and unexpected-error details are never logged (they could contain the URL).
- Missing secret → visitor sees a "could not send" error; attempt recorded as failed.
- Public/anon key on published pages is intentional (visitor-level access); full-access key is server-side only.
- Database secret store previously used for the webhook; tables record no timestamps for secret saves, so secret last-updated dates are not retrievable via available lookups.

## Open questions & assumptions

- Chat history before ~9 Oct 2026 was not visible; credentials pasted then are unknown.
- Has the old Google Chat webhook been deleted/revoked on the Google side? Deletion of the database entry does not revoke it; user was advised to remove it in Google Chat if it still exists.
- Real end-to-end delivery is now confirmed via a live test through the new server secret.