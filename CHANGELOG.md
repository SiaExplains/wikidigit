# Changelog

## 0.9.3 — 2026-12-28

### Changed
- About and Editorial Standards now say that posts about Lifous are the one exception to review before publication: they are written with AI from Lifous's own documentation, carry a disclosure and are published automatically after automated checks. Every other article is still approved by a person first.

## 0.9.2 — 2026-12-06

### Changed
- Cover records moved from one shared `content/cover-log.json` to one file per post in `content/covers/<slug>.json`. Two daily-post PRs open at the same time used to conflict because both appended to the same array; now each PR adds only its own file. Covers on the same date keep their order through a `seq` field. `scripts/cover-style.mjs` reads the folder, and its check of open post PRs reads only the cover files each branch added.

## 0.9.1 — 2026-10-27

### Changed
- Sheida Mohassesy's author profile has her photo, a real bio and her LinkedIn link, replacing the placeholder. Bylines now show an author's photo wherever one exists, including on article pages.

## 0.9.0 — 2026-10-27

### Added
- A WikiDigit 404 page with a search box and the latest stories, instead of the bare default. Broken pages show an error screen with a "Try again" button, and a fallback covers the case where the whole layout fails. Error pages are kept out of search results.
- Security headers on every response: HSTS, `nosniff`, a strict referrer policy, no framing, a locked-down Permissions-Policy, and a Content-Security-Policy in report-only mode. The `X-Powered-By` header is gone.
- Tables written in Markdown now render as real tables (remark-gfm).
- The home page's structured data tells search engines how to search the site.
- `scripts/compress-images.mjs` keeps article images at 200 KB or less, and `render-cover.mjs` compresses every new cover automatically.

### Changed
- Article images went from about 28 MB to 4.7 MB in total. Drawn covers are palette PNGs with the same URLs; twelve older photographic covers are now JPEGs, and their old `.png` URLs redirect permanently. Card and hero images tell the browser their display size, so phones download smaller versions.
- The Impressum cites § 5 DDG instead of the replaced TMG, and the Digital Services Act for third-party content.
- The Privacy Policy names Vercel as host, explains that Google Analytics 4 doesn't store IP addresses, says fonts are self-hosted, and marks AdSense as not active yet.

### Removed
- Leftover create-next-app SVGs from `public/`.

## 0.8.3 — 2026-10-22

### Changed
- Documentation brought up to date with the Phase 1–3 work. The bootstrap spec now describes the www canonical host, indexation rules, RSS, structured data, article types and disclosures, related-article scoring, the sticky-TOC-only sidebar, production-hidden ad slots, the trust pages, the env-gated Resend newsletter and contact form, tests and CI, and the cover-style rules. The README covers article types, disclosures, sourcing and corrections. The daily-post playbook adds `npm test` to its checks and explains how to resolve `cover-log.json` conflicts. The original init prompt is marked as historical.
- The bootstrap spec also covers this week's work: Consent Mode v2 and consent-gated Google Analytics, AdSense site verification (ads.txt and meta tag), the skip link and accessible landmarks, and the removal of `SearchBar`.

## 0.8.2 — 2026-10-22

### Fixed
- Screen readers no longer meet two nested, unnamed "complementary" regions on article, category, tag and archive pages. The sidebar is now one labelled section ("More from WikiDigit"), and article disclosures are marked as a note.
- The main navigation and the article's "On this page" menu are named, so screen readers can tell the two apart.
- The footer's column titles are level-2 headings, so pages like Contact no longer skip from the page title straight to level 3.

### Changed
- `scripts/cover-style.mjs --record <slug> --supplied` logs a supplied photo used as a cover. Supplied covers don't use up a palette or composition and aren't counted for the light-cover rule. The Picstea post's cover is now logged this way, so mint and isometric-diorama are free again for drawn covers.

### Removed
- The unused `SearchBar` component.

## 0.8.1 — 2026-10-19

### Fixed
- Keyboard users can jump past the navigation with a "Skip to content" link, the first thing Tab reaches on every page.
- The search and menu buttons now tell screen readers whether they are open, name the panel they control, and close with Escape, returning focus to the button.
- Every search field has a proper label, and the search clear button is announced as "Clear search".
- The cookie dialog is reachable before the navigation. Opening Cookie settings moves focus into it, Escape closes it without changing anything, and focus returns to where it came from.
- Footer small print (column headings, RSS link, copyright) was too faint to read. It now meets the WCAG AA contrast ratio.
- Links inside text on the Contact page are underlined, so they don't rely on colour alone.

## 0.8.0 — 2026-10-18

### Added
- AdSense site verification: `/ads.txt` lists Google as an authorised seller for our publisher ID, and every page carries the `google-adsense-account` meta tag. No ad script loads yet; that waits for Google's consent message.

## 0.7.0 — 2026-10-17

### Added
- Real cookie choices. The banner now offers Accept all, Reject all (just as prominent) and Customize, where analytics can be switched on or off on its own. **Cookie settings** in the footer reopens it on every page, so consent can be changed or withdrawn at any time; withdrawing also deletes Google Analytics cookies. A choice is asked again after 12 months, and choices made in the old banner carry over.
- Google Consent Mode v2. Every page starts with ad storage, analytics storage, ad user data and ad personalisation denied, set in `<head>` before anything else runs, and the reader's choice updates them.
- Google Analytics support behind `NEXT_PUBLIC_GA_ID`. The tag is only requested after the reader accepts analytics; without the variable nothing from Google loads at all.

### Changed
- The Privacy Policy explains how to change or withdraw consent through Cookie settings. The README lists what to set up in AdSense (Google's certified TCF consent message) before ads are switched on.
## 0.6.1 — 2026-10-11

### Changed
- Daily-post covers must now differ from the previous ones. `scripts/cover-style.mjs` keeps a log of each cover's palette and composition (`content/cover-log.json`), suggests allowed pairs from a menu of 12 palettes (4 of them light) and 12 compositions (`scripts/cover-template/styles.json`), refuses a palette used in the previous 4 covers or a composition used in the previous 3, and measures the finished PNGs' hue and lightness to warn when a new cover still looks like the last ones. The cover template takes its palette from CSS variables instead of hard-coding navy and blue, and the playbook's cover step uses the script.

## 0.6.0 — 2026-10-09

### Added
- Real newsletter signup with double opt-in, sent through Resend. Signing up emails a confirmation link (signed, valid 48 hours); the reader is only added to the list after clicking **Confirm subscription**. Nothing is stored before that, and the form gives the same answer for any address so it can't reveal who is subscribed.
- A working contact form. Messages are emailed to us with Reply-To set to the sender, and nothing is stored on the site. The email address stays on the page as a fallback.
- Spam protection on both forms: a hidden honeypot field, a minimum fill time, and a per-IP rate limit.
- Both forms appear only when Resend is configured (see README). Until then the site shows the existing "coming soon" and email-us versions.
- `.env.example`, and unit tests for tokens, validation, rate limiting and both form handlers, with Resend stubbed out.

### Changed
- The Privacy Policy covers the newsletter, the contact form and Resend as a processor.
- CI runs on Node 22, and tests run TypeScript through `tsx`.

## 0.5.1 — 2026-10-09

### Fixed
- The sidebar on article, category, tag and archive pages had its own scrollbar next to the page's. It now scrolls with the page; on articles only the "On this page" menu stays pinned.

## 0.5.0 — 2026-10-09

### Added
- Article types: an optional `type` field (news, analysis, explainer, guide, opinion). Anything other than news gets a label next to its category on the article, cards and hero, and a matching schema.org type (`AnalysisNewsArticle`, `OpinionNewsArticle`, `Article`). Nine analysis pieces and two explainers are labelled. The Editorial Standards page explains each label.
- Disclosures: an optional `disclosure` field shown above the article body. Both Emojar articles now disclose that Emojar is owned by WikiDigit's publisher; the first one had no disclosure at all.
- Category pages open with a short intro about what we cover, which also becomes their meta description.
- A collapsible "On this page" menu on phones and tablets, where the sidebar table of contents is hidden.
- Markdown image titles render as captions.

### Changed
- Related articles are ranked by shared tags and category instead of "newest post in the same category", so they are actually related.
- Inline images keep their own shape instead of being cropped to 16:9.
- The daily-post playbook and site spec describe the article types and when to add a disclosure.

## 0.4.1 — 2026-10-09

### Fixed
- Source backfill: 21 articles from May–July 2026 that had no source links were checked claim by claim against primary sources and major outlets. Each now links its sources inline and in a closing **Sources** line. Every one of them also had wrong or unverifiable details: invented figures, misdated events, quotes that were paraphrases, and claims no source supports. These were corrected or removed, and each article carries a dated correction note and an "Updated" date. Two headlines changed because they stated something untrue (Oracle, Qualcomm/Tenstorrent), and several others were reworded.
- The South Korea chip article reported a pre-announcement estimate ($1.3 trillion) as the plan. It is rewritten from the June 29 announcement (about 4,755 trillion won, $3.11 trillion) and moves to `/article/south-korea-samsung-sk-4755-trillion-won-chip-ai-plan`; the old URL permanently redirects there.
- Seven covers that contained garbled AI-generated text were redrawn as code (Decart, Google I/O, Stainless, Nvidia H200, Fable 5 export ban, Qualcomm/Tenstorrent, Together AI).

## 0.4.0 — 2026-10-09

### Added
- RSS feed at `/rss.xml` (the footer already linked to it, but it returned a 404).
- Editorial Standards page (`/editorial-standards`): sourcing, AI use, review, corrections and independence from advertisers. Linked from the footer, About, Contact and Advertise.
- Structured data: NewsMediaOrganization and WebSite on the home page, a ProfilePage for each author, and a breadcrumb trail (visible and in JSON-LD) on articles.
- Optional `updated` frontmatter field. It sets `dateModified`, the sitemap date and an "Updated" line on the article.
- `npm test`: SEO checks against the production build, and a GitHub Actions workflow that runs lint, typecheck, build and tests.

### Changed
- Canonical URLs, the sitemap, robots.txt and RSS now use `https://www.wikidigit.com`, the host the site is actually served from. Before, every canonical pointed at the apex domain, which redirects to www.
- robots.txt no longer blocks `/_next/`, which Google needs to load CSS, scripts and images.
- Search and tag pages are `noindex`. Unknown tags return a 404 instead of an empty page. Empty categories are `noindex` and left out of the sitemap until they have posts.
- Every page now has a canonical URL.
- Read time is computed from the article text instead of being typed by hand.
- Three early articles were rewritten from primary sources, each with a correction note: Runway's Series D, the Claude Opus 4 launch, and Bun 1.2. The Bun article was published as "Bun 2.0", a release that doesn't exist; it moves to `/article/bun-1-2-built-in-postgres-s3-text-lockfile`, and the old URL permanently redirects there. All three get new covers.
- About now describes how AI is actually used: AI-assisted drafts, a human reviews and approves every post. The claim that no AI-generated content is published is gone.
- Advertise no longer shows made-up audience numbers or CPM prices.
- Contact shows the email address instead of a form that only pretended to send. The newsletter strip says the newsletter is coming soon and links to RSS instead of pretending to subscribe people.

### Fixed
- The Dev Tools category page and its home-page row were empty: "Dev Tools" in frontmatter never matched the `dev-tools` slug.
- Table-of-contents links now jump to their headings (headings had no ids).
- Placeholder ad boxes ("AD · Leaderboard 728×90") no longer show in production.

### Removed
- Footer X and LinkedIn icons that linked to `#`, and the unverified `@wikidigit` Twitter handle in the page metadata.
- The open `images.remotePatterns` rule that let the image optimizer fetch any host on the internet; all images are local.

## 0.3.0 — 2026-10-09

### Added
- Author **Sheida Mohassesy**.
- Sidebar widgets for **Authors** (with post counts) and **Archive** (posts per month), on article, category, tag and archive pages.
- Monthly archive pages at `/archive/YYYY-MM`. Author and archive pages are added to the sitemap.

### Changed
- Authors reduced to Siavash Ghanbari and Sheida Mohassesy; Siavash Khalili, Maya Chen and Luca Romano are removed. Every post's byline was reassigned at random between the two (13 each), replacing the "WikiDigit" byline.
- Author article counts are now computed from the posts instead of being hardcoded.
- Avatars fall back to initials (the referenced avatar images never existed, so they showed as broken images). The avatar no longer nests a link inside another link on the Authors and About pages.
- The daily post playbook now picks a random author from `lib/authors.ts`.
- README replaced the create-next-app boilerplate with a description of the project, content and publishing workflow. The bootstrap spec covers the 9 categories, the two authors, FAQ, sidebar, archive and the content pipeline.

## 0.2.0 — 2026-10-09

### Added
- Categories **Tech**, **Robotics** and **Finance**. Category order (and the nav) now follows editorial priority: AI, Startups, Business, Tech, Science, Robotics, Finance, Security, Dev Tools.
- `content/topic-weights.json` with the target share of posts per category, and `scripts/pick-topic.mjs`, which picks the most under-covered topic for the next post.
- `scripts/render-cover.mjs` and `scripts/cover-template/`: hand-drawn HTML/SVG covers rendered to 1216×521 PNGs with headless Chrome.
- Optional `faq` frontmatter: rendered as a "Frequently asked questions" section with FAQPage JSON-LD.
- `docs/daily-post-playbook.md`: the steps for the scheduled daily post.

### Changed
- Article SEO: absolute image URLs in Open Graph, Twitter and JSON-LD; dropped the hardcoded 1200×630 OG size; added keywords, article section, `mainEntityOfPage` and `dateModified`; WikiDigit bylines are now an Organization instead of a Person.
- The NVIDIA H200 and South Korea chip posts move from Business to the new Tech category.
- Homepage and About copy list the full category set.
