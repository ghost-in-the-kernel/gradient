# Automated site review: `www.gradientai.com`

59 pages of `https://www.gradientai.com`, read on 2026-12-17 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

**1 major, 4 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 37 ran on this crawl; 4 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 119 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (4 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 269 addresses. 203 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/*` 268 listed, 51 read, 14 linked but not read, 203 not seen; e.g. `/press-gradient-ai-to-give-presentation-on-best-practices-for-choosing-ai-driven-risk-management-solutions/`, `/press-ai-powered-workers-compensation-claims-benchmarking-for-brokers/`, `/press-gradient-ai-launches-risk-management-life-cycle-solution-for-group-health/`, `/press-evolution-risk-partners-boosts-risk-projection-capabilities-with-gradient-ai/`, `/press-gradient-ais-sail-empowers-michigan-planners-to-improve-risk-projections-for-employer-groups/`
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 At least 30 links and buttons on 59 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details>
<summary>30 links and buttons listed</summary>

- `/` \`\<a `` href="https://www.linkedin.com/company/gradientai/">` ``, on 55 pages: /, /legal-terms/, /news/ and 52 more
- `/solutions/` \`\<a `` href="https://www.gradientai.com/contact/">` ``, on 14 pages: /solutions/, /how-it-works/, /property-casualty/ and 11 more
- `/solutions/` \`\<a `` href="https://www.gradientai.com/newsletter-subscribe/">` ``, on 14 pages: /solutions/, /how-it-works/, /property-casualty/ and 11 more
- `/solutions/` \`\<a `` href="https://www.gradientai.com/group-health/">` ``, on 2 pages: /solutions/, /how-it-works/
- `/solutions/` \`\<a `` href="https://www.gradientai.com/property-casualty/">` ``, on 2 pages: /solutions/, /how-it-works/
- `/careers/` \`\<a `` href="https://www.gradientai.com/blog-5-questions-with-m…` ``, on 2 pages: /careers/, /blog-5-use-cases-for-an-integrated-ai-strategy-for-group-health-carriers/
- `/careers/` \`\<a `` href="https://www.gradientai.com/5-questions-with-courtn…` ``, on 2 pages: /careers/, /group-health-blog-whats-next-for-ai-in-insurance-6-trends-to-watch-in-2025/
- `/group-health-blog-whats-next-for-ai-in-insurance-6-trends-to-watch-in-2025/` \`\<a `` href="https://www.gradientai.com/contact">` ``, on 2 pages: /group-health-blog-whats-next-for-ai-in-insurance-6-trends-to-watch-in-2025/, /blog-pc-insurance-has-hit-an-inflection-point/
- `/` \`\<a `` href="https://www.gradientai.com/gradient-ai-overview-gu…` ``
- `/health/` \`\<a `` href="https://www.gradientai.com/sail-solution-group-hea…` ``
- `/health/` \`\<a `` href="https://www.gradientai.com/wp-content/uploads/2026…` ``
- `/health/` \`\<a `` href="https://www.gradientai.com/solo-health-underwritin…` ``
- `/health/` \`\<a `` href="https://gradientstage.wpenginepowered.com/contact/…` ``
- `/health/` \`\<a `` href="https://gradientstage.wpenginepowered.com/newslett…` ``
- `/property-casualty/` \`\<a `` href="https://www.gradientai.com/workers-comp-carrier-sm…` ``
- `/who-we-are/` \`\<a `` href="https://www.gradientai.com/ai-solutions-overview/">` ``
- `/careers/` \`\<a `` href="https://www.gradientai.com/heather-burgess-ai-unde…` ``
- `/leadership-team/scott-gorlin/` \`\<a `` href="https://www.linkedin.com/in/scott-gorlin-67689b22/…` ``
- `/leadership-team/wat-tyler/` \`\<a `` href="https://www.linkedin.com/in/wattyler/">` ``
- `/leadership-team/heeren-pathak/` \`\<a `` href="https://www.linkedin.com/in/heerenpathak/">` ``
- `/blog-5-use-cases-for-an-integrated-ai-strategy-for-group-health-carriers/` \`\<a `` href="https://www.gradientai.com/blog-5-questions-with-b…` ``
- `/group-health-blog-whats-next-for-ai-in-insurance-6-trends-to-watch-in-2025/` \`\<a `` href="https://www.gradientai.com/podcast-generative-ai-a…` ``
- `/blog-move-beyond-static-workers-comp-reporting/` \`\<a `` href="https://www.gradientai.com/video-kim-wiswell-wci/">` ``
- `/blog-move-beyond-static-workers-comp-reporting/` \`\<a `` href="https://www.gradientai.com/press-gradient-ai-worke…` ``
- `/blog-pc-insurance-has-hit-an-inflection-point/` \`\<a `` href="https://www.gradientai.com/blog-managing-workers-c…` ``
- `/blog-pc-insurance-has-hit-an-inflection-point/` \`\<a `` href="https://www.gradientai.com/webinar-the-value-of-in…` ``
- `/blog-ai-human-adjuster/` \`\<a `` href="https://www.gradientai.com/press-gradient-ai-guide…` ``
- `/blog-ai-human-adjuster/` \`\<a `` href="https://www.gradientai.com/speed-vs-judgment-ai-gr…` ``
- `/blog-what-claims-teams-dont-know-is-costing-them/` \`\<a `` href="https://www.gradientai.com/white-paper-state-of-ai…` ``
- `/blog-what-claims-teams-dont-know-is-costing-them/` \`\<a `` href="https://www.gradientai.com/podcast-data-first-ai-s…` ``

Up to 8 more may not be listed: the crawl notes the first 5 different ones on each page \(/careers/ showed 9, 5 listed; /health/ showed 7, 5 listed; /group-health-blog-whats-next-for-ai-in-insurance-6-trends-to-watch-in-2025/ showed 6, 5 listed; and 1 more page\).

Each line stands for every one alike on a page: /property-casualty/ has 6 like its 4 listed; /who-we-are/ has 6 like its 4 listed.

</details>

## minor SITE-03 14 of the site's own links redirect before they arrive

**Why it matters.** Every click on one of these links costs an extra round trip before the page starts loading, and search engines see one page at two addresses.

**Likely fix.** Link to each page's final address \(with or without its trailing slash, as the server serves it\).

<details>
<summary>14 links</summary>

- `/group-health/` 301 to /health/
- `/hereen-pathak-bio` 301 to /leadership-team/heeren-pathak/
- `/2024/12/03/` 301 to /
- `/group-health-blog` 301 to /resources/
- `/pc-workers-comp/` 301 to /property-casualty/
- `/ai-underwriting` 301 to /health/
- `/2024/12/09/` 301 to /
- `/2025/11/13/` 301 to /
- `/2026/03/16/` 301 to /
- `/lines-of-business/workers-compensation-claims-solution` 301 to /
- `/lines-of-business/property-casualty-solutions` 301, 301 to /property-casualty/
- `/2026/11/09/` 301 to /
- `/2026/04/22/` 301 to /
- `/2026/10/13/` 301 to /

</details>

## minor SITE-17 7 pages have no description for search results

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details open>
<summary>7 pages</summary>

- `/legal-terms/` no meta description
- `/search/` no meta description
- `/leadership-team/scott-gorlin/` no meta description
- `/leadership-team/wat-tyler/` no meta description
- `/leadership-team/heeren-pathak/` no meta description
- `/category/gai/` no meta description
- `/category/pc-blog/` no meta description

</details>

## minor SITE-16 1 link on 59 pages points to a part of the page that is not there

**Why it matters.** A visitor clicks and nothing happens: the link names a \#part no element on the page has.

**Likely fix.** Give the part it means the id the link names, or point the link at the right one.

<details open>
<summary>1 link</summary>

- `/` \`\<a href="\#elementor-action%3Aaction%3Dpopup%3Aopen%26settin…\`, on every page

</details>

## minor SITE-18 1 address goes through a chain of redirects

**Why it matters.** Each redirect is another round trip before the page starts to load, and search engines may give up on a long chain.

**Likely fix.** Redirect each old address straight to the final one, and link to the final address.

<details open>
<summary>1 address</summary>

- `/property-casualty/` /lines-of-business/property-casualty-solutions → /pc-workers-comp/ → /property-casualty/ \(301, 301\)

</details>

## minor SITE-24 4 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Strict-Transport-Security.

<details open>
<summary>4 missing headers</summary>

- `/` no page of the site sends Strict-Transport-Security \(without it, browsers are not told to keep to https\)
- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)
- `/` no page of the site sends X-Content-Type-Options: nosniff \(without it, a browser may guess a file's type from its content\)

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
