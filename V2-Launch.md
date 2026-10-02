# V2 Launch — October 2, 2026

John authorized the final V2 release, launch announcement, master → main rename, repository/README/wiki updates, and sharing reminders. The article covers the design process, challenges, AI collaboration, staging, feature previews, CI, and the future; a deeper implementation walkthrough remains a future post.

## Delivered content

- Native article: [A new home for my work, writing, and curiosity](https://johnapaz.com/blog/website-v2-launch/).
- Split V1/V2 thumbnail uses AI-assisted screenshot composition; a separate unaltered V2 browser screenshot is embedded in the article.
- The launch leads Home featured content, Writing, and Blog.
- LinkedIn, Facebook, and Threads drafts: [launch-social-posts.md](https://github.com/johnapaz/johnapaz.github.io/blob/main/docs/launch-social-posts.md).
- Reusable AI disclosure: ai_assistance.level/detail, compact expandable pill. Actual role labels describe extent; no invented percentages. Historical articles are not relabeled without evidence.
- Google Photos was signed out and secure sign-in did not complete. The existing About portrait is the documented fallback; no claim of a newly selected Photos image.

## Release implementation

Site-wide static search covers site pages, article links, projects, talks, and media. Navigation uses a compact search icon. Production canonical URL is normalized; layouts include canonical/OG/Twitter metadata. The launch has BlogPosting structured data. Production has robots and a sitemap; staging remains noindex, analytics disabled, and independently deployed.

Source CI builds both production and staging. New scripts/check-site.py checks internal pages, assets/downloads/srcset, and fragments, plus launch placement/metadata. The staging repository runs that checker before deploying. Production builds specify repository/baseurl explicitly after CI exposed a missing GitHub-metadata inference.

Production remains native GitHub Pages from main/root after the authorized native branch rename. Integration remains v2 and staging remains a separate repo, with feature/pinned-ref selection. Both READMEs explain design authorship, AI assistance, technologies, and release flow. Build badges describe builds, not uptime.

## Evidence and limitations

Local production and staging safe Jekyll builds passed for 28 HTML pages and 705 internal links/assets/anchors. The staging privacy checker passed. An intentionally missing link was detected, then removed. JS syntax and whitespace checks passed. Live staging article/image/disclosure and search interactions verified. The inherited local Ruby 3 compatibility shim was used locally; canonical CI uses Ruby 2.7/Bundler 2.4.22.

Release PR: [#43](https://github.com/johnapaz/johnapaz.github.io/pull/43). Initial staging run [36996686851](https://github.com/johnapaz/johnapaz-staging/actions/runs/36996686851) succeeded. Final rollout evidence is recorded below.

Physical Fold6 verification is not claimed. External-link maintenance, dependency modernization, broader toolbar refinement, dark modes, monitoring/admin, and analytics retain their own backlog; internal validation does not satisfy all of #19. V2 launch does not silently close the operations scope of #22/#24.

## Recovery

[Release guide](https://github.com/johnapaz/johnapaz.github.io/blob/main/docs/releasing.md). Previous V1 production commit: 51809fc5f070650bdb8c8d408b09278db1fa5743. Revert the release merge on main and verify Pages; never deploy the staging artifact to production. Existing clone branch-update commands are documented in the guide.

## Completed rollout

- Source CI [36997434841](https://github.com/johnapaz/johnapaz.github.io/actions/runs/36997434841) passed both build configurations.
- [PR #43](https://github.com/johnapaz/johnapaz.github.io/pull/43) merged into v2 at 6e2aa6c901388e6099fa9a10cda7c94b11c6e975.
- Native master → main rename completed and retargeted the release PR. [PR #44](https://github.com/johnapaz/johnapaz.github.io/pull/44) merged into main at e1ded33305b0213170dca3644f268f470d566fa8.
- Native Pages deployment [36998885890](https://github.com/johnapaz/johnapaz.github.io/actions/runs/36998885890) succeeded. Pages serves main/root, retains johnapaz.com, and Enforce HTTPS is checked.
- Live production Home, Writing, Blog, launch article, search, index, robots, and sitemap returned HTTP 200. Production is indexable; launch canonical and social image point to johnapaz.com.
- Staging restored to follow v2 after the reviewed release candidate.
- Sharing reminders created for October 2 and October 5 mornings, America/New_York. Social posts remain drafts for John to share.

### Final sanity check

Production documentation reconciliation at 0479325765cafa5453324cc5763aba0d37b10351 passed CI 37000012538 and native Pages deployment 37000011890. Integration documentation at a9f34550f354bab130e6d6f9a9466be0de762994 passed CI 37000013811. Both repos’ descriptions, website links, and topics were updated. Staging DNS check succeeded and HTTPS enforcement is enabled. Live production confirms first launch cards on Home/Writing/Blog, expanded AI disclosure, loaded portrait, working résumé download, and three archive results for diversity. The staging build-info record identifies v2 at 6e2aa6c901388e6099fa9a10cda7c94b11c6e975 from deployment 36999409606; robots disallows crawling.

Settings have no classic branch protections or rulesets to migrate. Branch-rename issue #20 is completed. Search #26 records the shipped implementation while retaining broader mobile/index/performance acceptance. No physical-device or operations completion is claimed.
