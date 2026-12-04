# Tech Secure 360 content workflow

## Publishing

The owner authorized automatic article publishing on September 24, 2026.
The current cadence is three new or substantially improved articles per week,
scheduled in the Codex task for Mondays, Wednesdays, and Fridays at 9 AM America/Los_Angeles.
The schedule lives in Codex, not in this repository or Vercel. It uses the
local checkout and available GitHub access. There is no separate AI API backend.

Before a run, fetch the current GitHub main branch. Preserve unrelated changes;
use an isolated worktree when needed. Do not force push. Inspect recent commits
and the blog index to avoid repeating work after a retry.

1. Pick one topic from the backlog below, checking existing pages first.
2. Research current claims using primary sources. Prefer practical answers to
   questions customers ask when choosing an installation or repair service.
   Search-volume and ranking estimates are unknown unless backed by actual data.
3. Write in plain English. Use verified business facts from the site. Do not
   invent job stories, customer reviews, certifications, prices, warranties,
   performance statistics, or claims of personal experience. No ranking promises.
4. Reuse the current article layout, navigation, contact form and analytics.
   Create a unique, topic-specific graphic for every new or substantially updated
   post using the imagegen skill. Use a consistent midnight navy, mint and cyan
   palette and restrained Tech Secure 360 branding. Match the subject to the
   actual article: comparisons, explanatory illustrations or useful diagrams.
   Do not reuse generic photos or merely swap a headline on the same image.
   Do not present generated imagery as a real customer installation. Save the
   asset in the repository, inspect its accuracy and mobile crop, and update
   the article hero, blog card, social images and BlogPosting image together.
   Use descriptive alt text. If image generation fails, retain a draft and
   report the failure instead of publishing with a reused image. Link relevant service
   pages and related guides. Cite sources supporting technical or legal claims.
   For Greater Los Angeles readers, add a relevant service link in the article
   body where it helps them act. Use local examples or official local sources
   when geography changes the answer. Keep general troubleshooting titles focused
   on the symptom and avoid adding city names solely for search visibility.
5. Update all title, description, canonical, social and structured-data fields.
   Add the article to blog.html's cards and Blog schema, plus sitemap.xml.
   Use the actual publication date. When improving an article, preserve its URL
   and original datePublished; change dateModified only for substantive edits.
6. Run `python3 scripts/check_content.py` and `git diff --check`. Inspect the
   article in a browser at desktop and phone widths. Never submit a real lead
   form as a test. Review the diff for unrelated changes.
7. Commit only intended files and push a fast-forward update to main. GitHub's
   existing Vercel connection handles deployment. A rejected push requires
   fetching and reconciling changes, not forcing them.
8. Verify the live article, blog listing, image and sitemap. If deployment is
   delayed, inspect commit deployment status. Report an unverified release as
   unverified; do not publish a duplicate article on retry.

## Initial findings

The repository contained 36 articles before this workflow. Many early posts are
short outlines. Their length alone is not an SEO defect; useful missing detail,
unsupported claims and overlap are the reasons to improve them. The rental and
apartment articles overlap, while the apartment article does not address an
owner planning shared-building coverage. No dedicated installation-cost guide
or recorder-not-recording guide was present.

Analytics code is present, but access to analytics and Search Console reports
has not been established. We cannot currently measure leads, rankings, search
demand or organic traffic gains. Do not interpret a successful publish as proof
of traffic improvement.

## Topic backlog

| Order | Action | Topic and useful angle |
| --- | --- | --- |
| 1 | Published September 24 | Installation quote factors in Los Angeles; compare complete scopes, no invented prices |
| 2 | Published October 2 | DVR/NVR not recording: distinguish live view from saved footage, check schedules and storage without erasing recordings |
| 3 | Improved October 6 | Wired vs. wireless: explain power, local recording, cable routes and remote access separately |
| 4 | Published October 11 | Apartment-building planning for owners: entrances, mail areas, permissions, access to recordings; verify legal statements |
| 5 | Improved October 12 | Choosing an installer: practical quote checklist and handover checks, no unsupported certification claims |
| 6 | Improved October 11 | Recording retention: replace generic time recommendations with a storage-planning explanation and primary sources |

Choose a different useful topic if research or newly available performance data
supports it. Do not manufacture near-identical city pages for keyword variations.

## Editorial reference

Google recommends useful, reliable content and explicitly says it has no preferred
word count: https://developers.google.com/search/docs/fundamentals/creating-helpful-content

## Publication log

- 2026-09-24: Added installation-cost guide, blog card, Blog schema and sitemap
  entry. Created a unique installation-cost illustration after the owner requested custom graphics. Added content validation and this workflow.
- 2026-10-02: Added a DVR/NVR-not-recording troubleshooting guide, blog card,
  Blog schema and sitemap entry. Created a unique diagnostic illustration and
  emphasized evidence-preserving checks before formatting or resetting equipment.
- 2026-10-06: Substantially improved the wired-versus-wireless guide to separate
  power, connection, recording, cable-route and remote-access decisions. Added a
  custom comparison graphic and updated metadata, the blog card and sitemap.

- 2026-10-11: Published an apartment-building planning guide for owners and managers, including coverage goals, privacy review, account permissions, retention, cabling, and handoff. Substantially improved the existing footage-retention article with a storage-planning workflow and primary sources. Created a unique graphic for each article.

- 2026-10-12: Substantially improved the installer-selection guide with a scope-comparison checklist, independent license verification guidance, recording and retention questions, account ownership, acceptance testing, and owner handoff. Added a unique quote-comparison illustration and updated metadata, blog discovery, and sitemap.

- 2026-10-14: Substantially improved the night-vision guide with symptom-based
  troubleshooting for IR reflection, lens contamination, motion blur, backlighting,
  illumination, and recorded-video testing. Added a unique diagnostic illustration,
  primary manufacturer sources, internal links, updated metadata, blog discovery,
  and sitemap freshness.

- 2026-10-16: Substantially improved the camera-offline guide with a layer-by-layer
  diagnostic sequence covering power, PoE, cable, Wi-Fi, addressing, recorder health,
  and remote access. Removed unsupported frequency claims, added evidence-preserving
  guidance and primary manufacturer sources, created a unique diagnostic graphic, and
  updated metadata, blog discovery, and sitemap freshness.

- 2026-10-19: Substantially improved the false-motion-alert guide with a
  trigger-first diagnostic workflow, precise activity and exclusion zones,
  object-type selection, one-setting-at-a-time filter testing, scene and
  schedule fixes, and primary manufacturer sources. Added a unique detection-zone
  illustration and updated metadata, blog discovery, structured data, and sitemap freshness.

- 2026-10-21: Substantially improved the camera-system upgrade guide with a
  practical audit of recorded evidence, reliability, firmware support, account
  ownership, retention, compatibility, and coverage. Added repair-versus-upgrade
  decision guidance, primary CISA, ONVIF, and manufacturer sources, a unique
  system-audit illustration, internal links, updated metadata, blog discovery,
  structured data, and sitemap freshness.

- 2026-10-23: Substantially improved the camera-hacking prevention guide with a
  layered checklist covering device and cloud credentials, MFA, verified updates,
  internet exposure, network segmentation, account review, incident response, and
  unsupported-device replacement. Added primary FTC, CISA, and NIST sources, a
  unique layered-security illustration, internal links, updated metadata, blog
  discovery, structured data, and sitemap freshness.

- 2026-10-26: Substantially improved the power-outage guide with a complete
  recording-path audit, system-specific backup requirements, load-based UPS sizing,
  separate local-recording and remote-access goals, a controlled outage test, and
  recovery checks. Removed unsupported runtime promises, added primary manufacturer
  sources, a unique power-path graphic, internal links, updated metadata, blog
  discovery, structured data, and sitemap freshness.

- 2026-10-28: Substantially improved the home camera-placement guide with a
  purpose-first plan for entries and approaches, separate overview and detail
  views, pixel-density guidance, mounting-angle and lighting checks, protected
  power and data routes, and a recorded-video test checklist. Removed invented
  experience and burglary statistics, added primary manufacturer sources, a
  unique home-coverage graphic, internal links, updated metadata, blog discovery,
  structured data, and sitemap freshness.

- 2026-10-30: Substantially improved the cloud-versus-local storage guide with
  clear distinctions among NVR/DVR, edge, NAS and cloud recording; failure-mode
  comparisons; recording-mode, retention, bandwidth and account-control questions;
  a practical hybrid design; and an acceptance-test checklist. Removed blanket cost
  and “hybrid wins” claims, added primary manufacturer and CISA sources, a unique
  storage-path graphic, internal links, updated metadata, blog discovery, structured
  data, and sitemap freshness.

- 2026-11-02: Substantially improved the internet-speed guide with a path-first
  bandwidth plan based on recording destination, actual bitrate, simultaneous
  streams, upload, download, latency and packet loss. Removed unsupported fixed
  per-camera Mbps estimates, added a controlled measurement workflow, primary
  Axis, Ubiquiti and FCC sources, a unique network-path graphic, internal links,
  updated metadata, blog discovery, structured data, and sitemap freshness.

- 2026-11-04: Substantially improved the camera-resolution guide with a
  purpose-first comparison of 1080p, 2K and 4K; pixel-density planning for
  detection, observation, recognition and identification; field-of-view,
  distance, lens, lighting, motion and compression tradeoffs; and a recorded-
  footage acceptance test. Removed broad camera-by-area recommendations, added
  primary Axis sources, a unique overview-versus-detail graphic, internal links,
  updated metadata, blog discovery, structured data, and sitemap freshness.

- 2026-11-06: Substantially improved the camera-count guide by replacing generic
  home-size ranges with a coverage-job workflow for entrances, approaches,
  overview and detail views, blind spots, power, recording and acceptance tests.
  Added primary Axis planning sources, a unique property coverage-zone graphic,
  internal links, updated metadata, blog discovery, structured data, and sitemap
  freshness.

- 2026-11-09: Substantially improved the indoor-versus-outdoor camera guide with
  a location-first comparison of outdoor approval, IP and IK ratings, operating
  temperature, sun, corrosion, cable-entry sealing, privacy, window reflections,
  garage and covered-patio decisions, maintenance and acceptance testing. Added
  primary Axis sources, a unique split-environment graphic, internal links,
  updated metadata, blog discovery, structured data, and sitemap freshness.

- 2026-11-17: Substantially improved the security-camera-features guide by
  replacing a generic feature ranking with a buyer's checklist for recorded
  image quality, detection controls, recording and export, failure behavior,
  cybersecurity, support lifecycle and exact ONVIF compatibility. Added primary
  Axis, ONVIF and CISA sources, a unique feature-path diagram, internal links,
  updated metadata, blog discovery, structured data, and sitemap freshness.

- 2026-11-18: Substantially improved the security-camera-lighting guide with a
  purpose-first night-lighting plan covering visible light versus infrared,
  even illumination, fixture direction and shielding, reflections, motion-light
  timing, exposure changes and recorded acceptance testing. Removed unsupported
  deterrence claims, added primary Axis and National Park Service sources, a
  unique glare-versus-even-lighting diagram, internal links, updated metadata,
  blog discovery, structured data, and sitemap freshness.

- 2026-11-24: Substantially improved the after-a-break-in guide with a safety-
  first, evidence-preserving workflow for protecting the scene, documenting the
  recorder clock, selecting a complete incident window, exporting native-quality
  video, keeping an unchanged copy and recording transfer details. Removed vague
  claims, added primary LAPD, DOJ and Axis sources, a unique preservation-process
  graphic, internal links, updated metadata, blog discovery, structured data,
  and sitemap freshness.
