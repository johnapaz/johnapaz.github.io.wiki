> **October 21 update — build prerequisite resolved:** [#69](https://github.com/johnapaz/johnapaz.github.io/issues/69) is fixed through merged source [PR #70](https://github.com/johnapaz/johnapaz.github.io/pull/70) and staging-controller [PR #1](https://github.com/johnapaz/johnapaz-staging/pull/1). Declared Ruby 3.3.9 and frozen dependencies preserve patched ZIP. Exact-source staging, source CI and native production Pages pass; production is `2f7bb8a13e7f36678014d533b70ed19a4f6c54cc`. John delegated technical review/merge while retaining branches, PRs, checks and rollback.
>
> Browser-exclusion [PR #67](https://github.com/johnapaz/johnapaz.github.io/pull/67) includes the prerequisite. Candidate `e7200fc` passed frozen CI and live staging controls/persistence/consent/keyboard checks in [39679279467](https://github.com/johnapaz/johnapaz-staging/actions/runs/39679279467). No feature release or private Worker deployment is claimed. Saved staging `4fd49e45ea77bd59ed82ebb6b539e705a9b6c4de` was restored and verified in [39679563070](https://github.com/johnapaz/johnapaz-staging/actions/runs/39679563070). Worker coordination and full network/narrow/device acceptance remain. #68 retains its 6–10 hour estimate. [Current release notes](Release%E2%80%90Notes). Earlier blocker records below are history.

## October 21, 2026 — Browser exclusion, release notes and staging blocker

John reported initial owner Admin working and authorized beginning #66 with branching/cleanup, README/wiki updates and a release naming recommendation. [Draft PR #67](https://github.com/johnapaz/johnapaz.github.io/pull/67) branches from production `72042e2` as `feat/66-exclude-own-traffic`; feature commit `c1010eb`, documentation commit `0370188`.

Implemented a local browser collection opt-out with Undo and independent consent. An always-untracked preferences page, consent-panel control and Admin/dashboard source links make it usable per browser/device/environment. Historical visits remain in reports. No GA4 identity marker, report/cache change or permanent filter was added. README and operating/release guides were refreshed; an Unreleased changelog and branch audit were added. Proposed site release is **v2.0.1 — Cleaner analytics**; **v2.1.0 — Mentoring** stays reserved. [Release convention](Release%E2%80%90Notes). No tag or release was published.

Local analytics/exclusion/consent/environment regressions, all six protected backend tests, asset generation, syntax and whitespace checks passed. Source CI runs 39673997569 and 39674453453 passed both generated-site configurations and links. **Important limit:** source CI re-resolved rubyzip 3.4.0 down to 2.4.1 on Ruby 2.7, so it did not validate the committed lockfile dependency set.

The exact-SHA one-run staging preview [39675317815](https://github.com/johnapaz/johnapaz-staging/actions/runs/39675317815) failed before deployment: frozen staging installation rejects rubyzip 3.4.0, which requires Ruby >=3.0, under Ruby 2.7.8. [#69](https://github.com/johnapaz/johnapaz.github.io/issues/69) tracks the build/lockfile mismatch and CI enforcement. Staging UI/network review remains blocked; no candidate was deployed and the saved source was not changed. Previous selection is exact `4fd49e45ea77bd59ed82ebb6b539e705a9b6c4de`. No production/Worker deployment occurred.

[#68](https://github.com/johnapaz/johnapaz.github.io/issues/68) tracks an independent protected staging deployment for admin code/assets/backend, estimated at **6–10 engineering hours** (typically 1–2 working days once access/build prerequisites are ready). Existing live Admin already reports staging traffic. The issue includes isolation, auth, exact-source promotion, rollback and documentation criteria; no new infrastructure was provisioned.

Wiki Home, Roadmap, Workflow, Operations, sidebar and Release Notes were published through authenticated GitHub UI. Existing integration/unique branches were preserved; #55 retains remote retirement/dependency work. Next: resolve #69 in isolated maintenance, rerun exact-candidate staging review, coordinate private Worker assets, then obtain release review with exact production/rollback revisions.

## October 2, 2026 — Admin dashboard staging review

John approved direct staging implementation for #31. Published a simple branded /admin landing and clearly labeled synthetic-data analytics preview, with Prod/Staging tabs, 7/28/90-day comparisons, 1/2/3 widget columns, metric definitions, traffic/content/event/device/location widgets and operations shortcuts. Preserved the navigation/theme revision previously shown on staging. [PR #48](https://github.com/johnapaz/johnapaz.github.io/pull/48) holds the work; staging deployment [37015476958](https://github.com/johnapaz/johnapaz-staging/actions/runs/37015476958) succeeded at d2065ffc52b5345e00fb23a87c0fb22f330c842e. Local dual builds, links, analytics isolation and five backend security/mapping tests passed; desktop browser controls and saved preferences verified.

A proposed Cloudflare Access/Worker + least-privilege GA4 Data API backend is prepared but not provisioned. No private reports or credentials are in public output; production excludes the sample dashboard. Authentication/account provisioning, live report reconciliation, deployed access/revocation, source/deploy and independent health integrations, and physical Fold6 checks remain. #31 stays open. [Operations requirements and next steps](Site-Operations-and-Monitoring).

## October 2, 2026 — V2 production launch

John authorized the final launch. Published the launch article and audience-specific social drafts; added V1/V2 split thumbnail, actual screenshot, existing About portrait fallback, reusable AI-assistance disclosure, featured launch placement, search, SEO metadata, and dual-configuration CI/link checks. Native master → main rename and PR #44 production promotion completed; Pages and HTTPS verified. Both repo READMEs/details and wiki release status updated. Sharing reminders created for October 2 and October 5 mornings. [V2 launch](V2-Launch) holds source/deployment SHAs, evidence, recovery and limitations. Google Photos secure sign-in did not complete; physical Fold6 and broader operations remain follow-ups. Earlier entries below are history.

# Development journal

## Final integrated résumé and Education staging verification — October 1, 2026

v2 at `4bd9d60ebe07493902e3ac1b5e01faca1f9bfbc3` is live on staging. Canonical build and Pages deployment [36959030691](https://github.com/johnapaz/johnapaz-staging/actions/runs/36959030691) passed. Live build-info confirms the exact v2 revision. Browser verification confirms the dedicated Education heading, loaded official UCF mark, university name, Class of 2008, Bachelor of Arts in English and Technical Writing Track. The résumé enhancement from PR #40 is integrated. Requirements, Decision Log, Journal and Roadmap updates were independently fetched and compared with the prepared pages. Staging remains set to v2. Physical Fold6 review and production promotion remain separate release checks.

## Approved résumé storytelling — October 1, 2026

John approved the reviewed résumé prototype (“Love it, make it happen”) and authorized integration and wiki updates. [PR #40](https://github.com/johnapaz/johnapaz.github.io/pull/40) is merged into `v2` at `7b04338ababbfae33ed22cf80f223b7f4fa0811f`. Reviewed feature revision: `f645c66efcd49909e2abf10c6dc1b62716e9df60`. Staging selection is restored to `v2`. Education is a dedicated section with equivalent heading weight, an official UCF stacked black mark, University of Central Florida, Class of 2008, Bachelor of Arts in English and Technical Writing Track; committed at `4bd9d60ebe07493902e3ac1b5e01faca1f9bfbc3` following John’s request to give the degree appropriate prominence.

- Preserve the existing `/resume/` page composition and desktop identity/contribution columns, 32px gap and 20px vertical row padding. The approved enrichment adds content height without compressing the existing spacing.
- Each role now has a source-grounded impact statement and concise contribution summary, industry/team context, clickable work-type and technology badges, and expandable work details. The warm canyon palette, restrained raised surfaces and Bootstrap-style view controls remain consistent with the site.
- Chronology is the default: six recent roles, with PatientPoint, Pentaho and EA Tiburon available under earlier experience. Group by primary work type or industry; all nine selected roles participate in filtering and grouped views.
- Work type, industry, department/team and technology facets combine with AND. The filter panel starts collapsed. Badge clicks expose the corresponding facet. Copy view link preserves selections and anchors the recipient at experience. Reload and browser Back/Forward restore URL state; empty combinations have a clear recovery message.
- URL parameters are `view=type|industry`, `work`, `industry`, `team`, `tech`, and `earlier=1`. Chronology is implicit. Reset clears facets while retaining grouping. Unknown values are ignored, and unrelated parameters are retained.
- Mobile rows use a stacked timeline, wrapping badges, expandable details and a compact wrapping toolbar. Physical Fold6 visual confirmation remains pending; the connected review browser did not provide responsive viewport resizing.
- Evidence comes from the September 29 résumé and September 8 saved LinkedIn export. Live LinkedIn blocked retrieval. The work-sample packet's copied Bitbucket material in its Airbnb section was excluded from new Airbnb claims. Only supported metrics were included (PatientPoint 200+ users across two countries; EA 250+ wiki pages; Atlassian more than 10 external presentations). Team labels identify documented functional context rather than guessed official org names.

Canonical [feature PR CI](https://github.com/johnapaz/johnapaz.github.io/actions/runs/36957806761) and [feature staging build/deployment](https://github.com/johnapaz/johnapaz-staging/actions/runs/36957782584) passed. Live browser checks verified all three views, combined facets, badge toggling, empty state, reset, earlier-experience persistence, reload, Back and Copy view link; desktop spacing and absence of horizontal overflow were verified. [Résumé](https://staging.johnapaz.com/resume/#experience) · [Implementation notes](https://github.com/johnapaz/johnapaz.github.io/blob/v2/docs/v2-resume-story-prototype.md).

The prototype's original draft/pending statements are historical and superseded by this approval record. Production promotion remains a separately approved release step. Next sequence remains site-wide search #26, toolbar refinement #38, then release checks.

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
