<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-03: 14 of the site's own links redirect before they arrive

Filed from the crawl of 2026-12-17, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix:** Link to each page's final address (with or without its trailing slash, as the server serves it).

**Where:**

- https://www.gradientai.com/group-health/: 301 to /health/
- https://www.gradientai.com/hereen-pathak-bio: 301 to /leadership-team/heeren-pathak/
- https://www.gradientai.com/2024/12/03/: 301 to /
- https://www.gradientai.com/group-health-blog: 301 to /resources/
- https://www.gradientai.com/pc-workers-comp/: 301 to /property-casualty/
- https://www.gradientai.com/ai-underwriting: 301 to /health/
- https://www.gradientai.com/2024/12/09/: 301 to /
- https://www.gradientai.com/2025/11/13/: 301 to /
- https://www.gradientai.com/2026/03/16/: 301 to /
- https://www.gradientai.com/lines-of-business/workers-compensation-claims-solution: 301 to /
- https://www.gradientai.com/lines-of-business/property-casualty-solutions: 301, 301 to /property-casualty/
- https://www.gradientai.com/2026/11/09/: 301 to /
- https://www.gradientai.com/2026/04/22/: 301 to /
- https://www.gradientai.com/2026/10/13/: 301 to /

## Items expected open

- `SITE-03-13dfa689` /pc-workers-comp/: redirects (301) to https://www.gradientai.com/property-casualty/ (since 2026-12-17)
- `SITE-03-6196c29b` /ai-underwriting: redirects (301) to https://www.gradientai.com/health/ (since 2026-12-17)
- `SITE-03-661f7fab` /2026/04/22/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-66a8d5b0` /2025/11/13/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-684dd928` /2026/11/09/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-79975540` /lines-of-business/property-casualty-solutions: redirects (301) to https://www.gradientai.com/property-casualty/ (since 2026-12-17)
- `SITE-03-86823ce1` /lines-of-business/workers-compensation-claims-solution: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-946f5212` /hereen-pathak-bio: redirects (301) to https://www.gradientai.com/leadership-team/heeren-pathak/ (since 2026-12-17)
- `SITE-03-a65b2a2b` /group-health-blog: redirects (301) to https://www.gradientai.com/resources/?e-filter-668c7cf-category=group-health-blog (since 2026-12-17)
- `SITE-03-b5e05d89` /2026/03/16/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-ba83600d` /2026/10/13/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-e121fcb0` /2024/12/03/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)
- `SITE-03-ed5cf4fe` /group-health/: redirects (301) to https://www.gradientai.com/health/ (since 2026-12-17)
- `SITE-03-fd82071c` /2024/12/09/: redirects (301) to https://www.gradientai.com/ (since 2026-12-17)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
