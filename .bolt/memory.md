# Project memory

## Product intent & audience

- Website includes a public contact form that sends notifications to a Google Chat webhook; notification config stored in a database table, referenced by name from server code.
- Project uses a database service with auto-provided server-function secrets (connection URL, public anon key, full-access service key, two newer key sets, verification set) plus a GitHub secret for mirroring code to a second repository.

## Brand personality & voice

- User receives clear, structured security/status reports in tables and bullet lists; values plain-language explanations of technical findings.

## Visual design & UX direction

- Logo existed as of ~9 Oct 2026 (user asked about it); no other visual details inferred yet.

## Decisions, constraints & rationale

- All secrets kept out of source code; code references secrets by name only. Full-access key is server-side only; public key on published pages is intentional (visitor-level access).
- Google Chat webhook URL stored in database (not visitor-reachable). Old webhook token replaced ~9 Oct 2026, but old link's deletion in Google Chat was never confirmed; current link/token still appears in chat history.
- Database secret store is empty; database tables record no timestamps for secret saves.
- Secret last-updated dates are not retrievable via available lookups (names only); GitHub secret not visible from the app side.

## Open questions & assumptions

- Chat history before ~9 Oct 2026 (earlier sessions, including initial contact-form/Google Chat setup) was not visible; any credentials pasted then are unknown.
- Has the old Google Chat webhook been deleted/revoked on the Google side?
- Rotation of the current Google Chat webhook recommended since it appears in chat history — pending user decision.
- GitHub mirror secret's last-update status unverified.