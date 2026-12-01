# biblegamesproject.com migration (planned)

The maintainer wants to rebuild biblegamesproject.com (currently Google Sites) in the
style of the supporter page (`public/donate/`) without losing search rankings.

`current-site.json` is an audit of the live site (crawled 2026-12-01): every page's
URL, title, headings (with their real tag), description, links and image counts.

Rules agreed with the maintainer:
- Keep every URL path exactly; 301-redirect anything that must change, plus the old
  `/game-2-the-lost-sheep` and `/game-3-true-christ` URLs that still rank but return 404.
- Keep the same heading tags (H1/H2/H3) and texts by default. The maintainer sometimes used
  an H2 as a visual title on purpose. Propose heading changes, never apply them unasked.
- Keep titles, texts and outbound links; links point directly to their targets (Google Sites
  wraps them in google.com/url redirects).
