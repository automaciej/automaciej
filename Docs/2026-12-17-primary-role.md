# Primary role: artist, production or engineering

Date: 2026-12-17. Replaces the 2026-11-09 doc, which defined `original` from writing credits; that mixed
what part Maciej played with whether the music is original. A "main artist" role was tried and
dropped: it reads oddly for collaborations. A fourth category for solo releases is possible later.

`/music/` lists everything Maciej worked on. Each release has a primary role
(`partials/release-primary-role.html`), resolved in this order:

1. Front matter `primary_role`, when set. The only way to say `engineering` (mixing and recording
   credits appear on productions too).
2. `artist`: his name is in `artist` (solo, or with Gaia Marenghi), or his own credits (release or
   track level) include `music`, `lyrics`, `composer` or `songwriter`, or `arranger` when
   `composition_origin` is `cover` or `standard`. That covers Funksters (composer credit), Zoe Hayter's
   three songs he co-wrote, and Triste and Estate.
3. `production`: the default; someone else's release he helped make.

Original, cover or standard is `composition_origin`, a separate field; it matters to the role
only for the arranger rule.

## Where the role shows

- Cards (`partials/music-preview-card.html`) end with a `.music-preview-role` strip: "Artist",
  "Production" or "Engineering", shown from 1024px up only. Artist is a solid accent fill;
  Production and Engineering share a light accent tint.
- Filtered lists, each with its own feed (`index.xml`): `/music/engineering/` and `/music/artist/`
  (`content/music/<name>.md`, `layout: role-list`, front matter `role`; there is none for
  production). All releases also stay in `/music/`, the homepage preview and `/music/index.xml`.
  `/music/originals/` redirects to `/music/artist/`; its old feed is gone.
- `/music/index.txt` groups by Engineering, Production, Artist (see `2026-10-16-site-architecture.md`).
- Tests: `TestPrimaryRole` and `TestReleaseTextList` in `util/test_site_expectations.py`.
