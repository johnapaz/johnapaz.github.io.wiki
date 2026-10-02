# Site operations and monitoring

Owner: John Paz. Parent issue: [#24](https://github.com/johnapaz/johnapaz.github.io/issues/24).

## Approved scope

- Public status and tested outage/recovery alerts: #30. Availability, build activity, and audience engagement are distinct signals. Show timestamps and Unknown/stale states.
- Owner-first /admin dashboard: #31. Simple branded public introduction, protected dashboard and restricted data, selectively revocable read-only sharing. No client-only password gate or private data in public static assets. Authentication/routing provider remains to be selected. Toolbar navigation is handled in a separate session.
- Analytics: #32. Traffic sources, popular content, resume downloads, portfolio engagement, outbound and contact clicks. Clicks are not completed inquiries.

## Accepted analytics decision — October 2, 2026

John resumed this workstream and requested analytics first. He subsequently approved tracking staging in a separate GA4 property. This supersedes the earlier analytics-last sequence and no-staging-tracking requirement for this workstream. Local development and /admin remain excluded.

Two dedicated properties and HTTPS web streams were created under the existing Paz Web Development account:

| Environment | Property | Measurement ID |
| --- | --- | --- |
| Production | johnapaz.com — Production | G-1ESYN701VR |
| Staging | johnapaz.com — Staging | G-68CVWTTNZ4 |

Reporting timezone is New York, currency USD. Enhanced measurement and Google Signals are off. Advertising personalization is disallowed in all regions. User/event retention is 14 months, with reset on new activity off. Mia’s property was unchanged.

## Implementation and verification

[PR #45](https://github.com/johnapaz/johnapaz.github.io/pull/45) contains consent-gated configuration-driven tracking, persistent consent/withdrawal controls, privacy disclosure, minimized events, and separate hostname/environment gates. IDs are public identifiers; no reporting credentials are stored in source. Prefer an authenticated provider link for the first admin version; embedded reports require server-side access control.

Local consent/withdrawal/payload/isolation checks passed. Initial Jekyll/link CI passed. The configuration revision is awaiting CI and staging validation. Actual event receipt is not yet verified; do not mark #32 complete until both environments are verified. Source setup/rollback instructions: docs/analytics.md.
