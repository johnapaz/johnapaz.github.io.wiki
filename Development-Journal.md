# Development journal

Capture concise outcomes and the reasoning worth revisiting or writing about. Link to issues, commits, screenshots, and experiments. Keep private conversation transcripts out of the public wiki.

## September 30, 2026 — Project record and staging prerequisite

- **Context:** John requested a staging issue before v2 development and a separate wiki for ongoing requirements, decisions, configurations, and the roadmap.
- **Completed:** Created [#25](https://github.com/johnapaz/johnapaz.github.io/issues/25), linking staging to v2 and the broader delivery strategy. Established this wiki's navigation, phase-based roadmap, decision log, configuration baseline, and contributor/AI session protocol.
- **Preserved:** The existing [V2 requirements](V2-Requirements), including exact approved homepage text and the responsive prototype scope. This entry does not replace that page's detailed requirements.
- **Verified:** Inspected existing wiki content and site source at `5e9afa9`. Published the development record through the authenticated GitHub web interface after terminal Git authentication was blocked by network policy. Live DNS/HTTPS and deployment settings were not checked in this session.
- **Open:** Staging approach, v2 platform, remaining design choices, and delivery dates. See the requirements and relevant issues for details.
- **Next:** Resolve #25 and coordinate with #21 before implementing the responsive homepage prototype. Design exploration may continue.
- **Writing angle:** How a personal site balances hiring needs with useful public resources, and how a shared project record supports work across AI sessions.

## Entry template

### YYYY-MM-DD — Session outcome

- **Goal / issue:**
- **Changed:**
- **Decisions and rationale:**
- **Verified / evidence:**
- **Unresolved or blocked:**
- **Next step:**
- **Potential article material:**


## September 30, 2026 — First responsive homepage prototype

Implemented on `v2` at [b6f9217](https://github.com/johnapaz/johnapaz.github.io/commit/b6f92177f4430608405dae4f916e1a3fd2536ef0), retaining Jekyll/Editorial. Exact introduction, circular portrait, persistent navigation and desktop introduction, normally scrolling square grid, mobile stacking, and professional/download access are in place. Applied the canyon palette update received during implementation.

Safe local Jekyll build and 21-page staging checks passed. Chromium passed 17 viewport sizes, including Fold6 cover/unfolded portrait/landscape, same-page folding/resizing, keyboard skip navigation, 200% text sizing overflow, local links/assets/PDF, and square-card geometry. Local Ruby 3.2 needed scratch-only compatibility helpers; unmodified Ruby 2.7 CI remains canonical.

[Prototype review guide, test matrix, and screenshots](https://github.com/johnapaz/johnapaz.github.io/blob/v2/docs/v2-homepage-prototype.md). Galaxy Z Fold/Fold6 is now a required review class. Physical Fold6 Samsung Internet/Chrome testing remains pending.

Next: review card curation/grouping/order, typography, final palette roles, imagery, and Work label before extending other pages. Confirm Threads URL and refresh downloads (#27). Writing temporarily anchors to the grid; Work and About use existing pages. Broader accessibility/multi-browser testing and search remain open. #23 stays open; staging HTTPS remains #28. Production publishing configuration is untouched.

Writing angle: evolving a static-site foundation while accommodating concurrent requirements changes, and distinguishing responsive simulations from physical foldable validation.
