Last updated: September 30, 2026.

## Purpose and principles
Share what John knows, document what he makes, and help people find reasons to work with him. Support professional opportunities, useful guides, writing, speaking, and experiments. The site should remain useful outside a job hunt and accommodate interests beyond the tech industry.

Design principles: **Clear, Clean, Clever**. Clarity takes priority. Avoid crowded compositions and confusing navigation. Pages must work independently for people arriving through shared links, including paz.tips.

## Navigation and content
Primary navigation: **Home | Writing | Work | About**. Work is a provisional label.
- Home: a personal introduction and curated paths into the content.
- Writing: articles, practical guides, and project journal entries.
- Work: professional overview/web resume, experience, capabilities, project case studies, and talks/presentation videos.
- About: personal interests, background, and approach, distinct from the professional overview.
- Resume means downloadable versions, not a separate top-level section. Provide clear access throughout the site (#27).
- Search (#26) and contact should be easy to reach.

## Homepage requirements
Reference: https://baleon.netlify.app/
- Persistent top navigation on desktop.
- Persistent left introduction while content on the right scrolls, matching Baleon.
- One normal page scrollbar, without a separate scrolling pane.
- The left introduction shares the main background, with no enclosing panel or divider.
- Spacious square grids on the right. Content selection, grouping, ordering, and final tile details remain open.
- On mobile, the introduction appears above the content and scrolls normally.

### Exact sidebar content
Circular avatar, with two lines to its right:

**John A. Paz**  
**Writer | Speaker | Human**

Large headline: **Curious, Creative, Clever**

Smaller supporting line: **Clear Communication**

Welcome paragraph:
> Welcome to the online home for my projects. Here you can review my work, read my writing, or learn how to do something new. I love hearing from you, get in touch!

Links: Threads, Instagram, LinkedIn, GitHub. Make “get in touch!” a direct contact link. Confirm destinations before implementation. Missing avatar and URLs may use clearly identified prototype placeholders.

Journal-style imagery may be explored later and is not part of the initial commitment.

## Other page directions
- About: Nomod portrait/introduction composition in the supplied screenshot. Demo author/team sections are not requirements.
- Writing: grid and list views, following the supplied presentation.
- Article: simple initial reading layout, following the supplied presentation.
- Work: professional overview, projects, and speaking. Detailed layout remains open.
- Talk pages may include video, a description, event/date, and slides or transcripts when available.
- Supporting pages: search results, contact, and 404 recovery.
- Useful guides should identify scope and when instructions were last reviewed.

## Prototype color direction (September 30, 2026)
Use the canyon-inspired palette for the first homepage prototype. This is an accepted direction to test in context, with final color tokens and usage subject to visual and accessibility review.

| Swatch | Hex | Initial role |
| --- | --- | --- |
| Pale sand | `#F2D8A8` | Light page background |
| Muted taupe | `#92795D` | Secondary surfaces or restrained details |
| Warm stone | `#BEA17F` | Content card or section surfaces |
| Deep espresso | `#2B1605` | Primary text and dark contrast |
| Rust brown | `#754116` | Links and small accents |

Keep the introduction blended into the page background. Check text and interactive contrast, hover/focus states, and mobile readability in the working prototype before settling exact combinations. The palette comes from the supplied canyon image; typography, grid organization, imagery, and the Work label remain open.

## References and open decisions
References: johnapaz-concepts.pptx and supplied Baleon/Nomod screenshots. Baleon defines initial homepage structure and scrolling; Nomod informs About/search; Journal is a possible later image treatment.

Earlier compact homepage concepts were rejected as too busy. Platform/theme, typography, final palette application, final imagery, Work label, homepage grid organization, and content selection are not locked. Assistant-proposed placeholder headlines and grouping are not approved requirements.

## First implementation milestone
**V2 — Responsive homepage prototype**

Establish staging (#25) before v2 implementation. Deliver an isolated responsive homepage preview with the exact introduction, desktop persistence, square grids, navigation, and mobile layout. Review with John before extending to other pages or production launch. No deadline has been specified. This milestone is a prototype, not the full v2 launch.

## Related issues
- [#22 — Version 2 delivery](https://github.com/johnapaz/johnapaz.github.io/issues/22)
- [#23 — Design exploration](https://github.com/johnapaz/johnapaz.github.io/issues/23): homepage direction established; broader work remains.
- [#25 — Staging prerequisite](https://github.com/johnapaz/johnapaz.github.io/issues/25)
- [#26 — Search](https://github.com/johnapaz/johnapaz.github.io/issues/26)
- [#27 — Resume downloads](https://github.com/johnapaz/johnapaz.github.io/issues/27)

The wiki records requirements and decisions for contributors and AI sessions. Executable configuration belongs in the source repository; public project entries explain the choices and lessons.
