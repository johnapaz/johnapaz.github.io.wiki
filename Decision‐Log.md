# Decision log

Record consequential choices with their date, status, rationale, alternatives, and evidence. Statuses: **Proposed**, **Accepted**, **Superseded**. Preserve replaced decisions and link to their successors.

## D001 — Use the wiki as the ongoing project record

- **Date:** September 30, 2026
- **Status:** Accepted
- **Decision:** Use this wiki for requirements, decisions, configuration context, the roadmap, and development history. Use issues for actionable tasks and the source repository for executable configuration.
- **Rationale:** Give future contributors and AI sessions a shared record and preserve material for public writing about the project.
- **Source:** John's request to use the wiki for development tracking and AI session continuity.

## D002 — Resolve staging before v2 implementation

- **Date:** September 30, 2026
- **Status:** Accepted
- **Decision:** Establish and validate an isolated staging workflow before implementing v2. Design exploration may continue.
- **Rationale:** Review the redesign while the current site remains live.
- **Open alternatives:** Shared staging versus per-PR previews; provider, URL, and promotion approach remain undecided.
- **Source:** [#25](https://github.com/johnapaz/johnapaz.github.io/issues/25).
- **Scope note:** Staging and wiki setup are separate, related efforts.

## D003 — Initial homepage direction

- **Date:** September 30, 2026
- **Status:** Accepted
- **Decision:** Follow the homepage structure, scrolling behavior, mobile adaptation, and exact copy recorded in [V2 requirements](V2-Requirements).
- **Rationale:** A spacious personal introduction and clear paths into John's work and writing support the Clear, Clean, Clever principles.
- **Alternatives:** Earlier compact concepts were rejected as too busy. Journal-style imagery is a possible later exploration.
- **Open choices:** Platform/theme, typography, palette, imagery, Work label, grid organization, and content selection.
- **Evidence:** Existing V2 requirements, wiki commit `2ca2f68`.

## New decision template

- **ID and title:**
- **Date:**
- **Status:**
- **Decision:**
- **Rationale and alternatives:**
- **Consequences / affected requirements:**
- **Evidence:** Issue, commit, prototype, or user approval.
- **Supersedes / superseded by:** If applicable.
