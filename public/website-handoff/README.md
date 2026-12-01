# Handoff: biblegamesproject.com rebuild

Temporary files for the agent that rebuilds biblegamesproject.com in its own BGP app.
They are served from https://bgp-the-lady-of-lourdes.pages.dev/website-handoff/ and can
be deleted from this repo once the new site has copied them.

- `current-site.json` — audit of the live Google Sites site (crawled 2026-12-01): for
  every page its path, title, meta/og description, canonical, headings with their real
  tag (H1/H2/H3), internal links, external links (already decoded from Google's
  `google.com/url?q=` wrapper) and image counts. Re-crawl the live site for full texts
  and images; use this file to check nothing was lost.
- `supporter-page-files.txt` — every file of the supporter (donation) page, one path per
  line, relative to https://bgp-the-lady-of-lourdes.pages.dev. Download them all to copy
  the page and its visual style. Read `/donate/README.md` and `/donate/STATS.md` first.

The daily statistics job (`tools/donate-stats/` in the-lady-of-lourdes repo) is not
served here. It is untested and needs platform credentials; ask the maintainer before
rebuilding it.
