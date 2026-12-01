# Have & Share Coaching: agent instructions

Static website for Have & Share Coaching, the life coaching and corporate facilitation practice of Claudina Hafenscher, Gauteng, South Africa. Live at https://haveandshare.co.za. Built and maintained by DB23. This repo is public: do not add client-internal notes, personal data or anything not already on the live site.

## Layout

- `index.html` plus one HTML file per page: service pages (`individual-holistic-coaching.html`, `group-holistic-coaching.html`, `corporate-holistic-facilitation.html`, `international-leadership-facilitation.html`), method pages (`positive-intelligence-coaching.html`, `mbit-coaching.html`, `educational-kinesiology.html`, `reality-check.html`), `about.html`, `contact.html`, `book-coaching.html`, `privacy-policy.html`, `blog.html` and the `blog-*.html` articles.
- `styles.css` (source) and `styles.min.css` (what the pages link). `script.js`.
- `assets/images/`, `assets/documents/`.
- `sitemap.xml`, `sitemap.xsl`, `robots.txt`, `llms.txt`, `404.html`, the IndexNow key `.txt` file.
- `.htaccess`: redirects, security headers, caching.
- Root `.md` files: SEO/AEO working documents. Not site pages.

## Commands

No build step, no package.json, nothing to install. Open the HTML files in a browser or serve the folder with any static server.

## Checks before calling work done

The repo has no scripts, tests or linter. Check by hand and say what you could not verify:

- Every edited page still has one H1, a canonical tag, and JSON-LD that parses as valid JSON.
- Visible FAQ text and `FAQPage` JSON-LD match each other.
- New or renamed pages are in `sitemap.xml`, and sitemap `lastmod` matches a real edit.
- A change to `styles.css` is mirrored in `styles.min.css`, because the pages link the minified file.
- View at phone width (about 375 px) with no horizontal scroll.

## Deploy

The site is served by Apache (cPanel style) using the root `.htaccess`: HTTPS and non-www redirects, `/index.html` to `/`, legacy URL redirects, a Content-Security-Policy and other security headers, gzip and caching. The `.htaccess` blocks `*.zip` and some internal planning files from being served. Anything else in the repo root, including the root `.md` working files, would be public if uploaded, so upload only site files. How uploads are done is not documented here. Ask Deon before deploying.

## Repo rules

- Standardise blog post JSON-LD on `BlogPosting` (not `Article`), and include `BreadcrumbList` on blog posts. [dev-instructions-schema-fixes-2026-08-12.md]
- Schema edits are JSON-LD inside `<head>` only; validate each edited block before committing. [dev-instructions-schema-fixes-2026-08-12.md]
- Do not make credential, accreditation or licence claims (for example PQ, mBIT, Brain Gym, EcoMetric, COMENSA, ICF) beyond what the site already says. Ask Deon first. [TASKS.md]
- Keep the Google Business Profile and `ProfessionalService` schema local (Gauteng); do not create "Life coach <city>" pages or translated versions. [TASKS.md]
- Keep the named-crawler allow list in `robots.txt`; do not add `/ai/*.json` files. [AI-READINESS-PLAN-2026-10-20.md]
- Do not edit `.htaccess` without asking: the Content-Security-Policy limits which scripts, frames and form targets are allowed (booking and analytics hosts). [.htaccess]
- Keep trademark marks consistent with the site (for example Diagnose Before You Fix, Reality Check, EcoMetric, PQ); ask Deon if unsure which form is correct. [TASKS.md]

## Owner defaults (DB23)

This repo is maintained by DB23 (Deon Botha, Cape Town). Agents running on Deon's
own machine also load his global profile. This section is for cloud runs (such as
Codex cloud) that can't see it. Anything earlier in this file that is specific to
this repo wins over this section.

- Locale: en-ZA, ZAR, DD/MM/YYYY, metric, +27 phone numbers.
- Mobile-first: assume a mid-range Android phone on a metered connection.
- The package manager follows the lockfile present. Don't add dependencies or new
  top-level folders unless the task asks for them.
- Secrets live in environment variables, never in code or committed files. If you
  find a literal key, stop and flag it.
- Spec first: if the task is ambiguous, ask one focused question rather than guess.
- Before calling work done, run the checks this repo has (listed above). If there
  are none, say what you couldn't verify instead of implying it passed.
- Mark anything you couldn't confirm. Never present an inference as fact.
- Client websites keep the footer credit "Website by DB23" linking to
  https://db23.co.za with rel="noopener". Never write "all rights reserved" for DB23.
- Design: unless the brand guide says otherwise, avoid generic-AI tells: cream or
  beige backgrounds, purple-to-blue gradients, glassmorphism, italic serif display
  headings, "01 —" section labels, monospace eyebrow labels, pill buttons
  everywhere, emoji as icons, a centred hero over three identical cards.
- Stop and ask before anything destructive or that leaves the repo: deleting data,
  force-push, production deploys, database migrations, sending messages.
- Finish every task by updating the repo's handoff file: the status or handoff
  file this document names above if there is one, otherwise HANDOFF.md in the repo
  root. Record what changed, decisions made, next steps, open questions for Deon.
