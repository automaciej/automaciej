# Site architecture reference

Date: 2026-10-16

Detailed description of how the site is put together, moved out of `CLAUDE.md`
so that file can stay generic. Counts and lists below are a snapshot of this
date; check the repo for current numbers.

## Content vs. data

- **Content pages** (`content/`): Jogger (Polish blog), English blog (`/blog/`),
  music releases (`/music/<slug>/`), app support/landing pages, genres
  taxonomy, static EPK pages (bio, photos, press, performances).
- **TOML data files** (`data/`): performances
  (`data/performances/`), and a couple of not-yet-migrated music releases
  (`data/music/`).

### Music releases

Releases are content pages: `content/music/<slug>/index.md` (YAML front
matter: title, artist, genres, release_date, project, image, credits, links),
rendered by a dedicated single-page layout. `data/music/*.toml` only holds the
newest release or two that have not been migrated; new releases follow the
`content/music/<slug>/` examples, not the TOML format.

Releases sit directly under `/music/`, beside other kinds of `/music/<thing>/` pages
(performances, credits, the per-service lists, projects). `/music/` itself is the
release list; there is no `/music/releases/` section any more. A page counts as a
release when it has `Params.release_date`; templates get them from
`partials/release-pages.html` and never from a section lookup. A release slug must not
equal another `/music/` page name (tested).

Redirects: releases that existed on 2026-10-16 carry `aliases: [/music/releases/<slug>/]`,
and `/music/` aliases `/music/releases`. New releases must not get an old-style alias;
the frozen list is `LEGACY_RELEASE_SLUGS` in the tests, so a copied alias fails the
build. The old `/music/releases/index.xml` feed is gone; `/music/index.xml` replaces it.

### Release page: one button, no second set of listen links

Every service icon above the title is a listen link, so nothing below repeats them. A release with a
`links.streaming` (HyperFollow) link gets one `.release-button` in the header, after the date: "Listen now",
or "Pre-save" while the article has `.is-unreleased` (set by `unreleased.js`; without JS it reads
"Listen now"). It replaces the old `presave-button`. (Since then the button is rendered only before the
release date, or after it for a release with no service icons; see `partials/release-links.html` and
the "Release `links` front matter" section below.) The block below the description
(`partials/music-playback.html`) holds only tracks: an album (`single: false`) gets a plain numbered list
(`music-playback-album.html`); any other release with tracks keeps per-track credits and links
(`music-playback-tracks.html`).

### Plain-text release list

`/music/index.txt` is the same release list as `/music/`, as copy-pastable Markdown served as
plain text: grouped by primary role (Engineering, Production, Artist; see
`Docs/2026-12-17-primary-role.md`), oldest first inside each group, one bullet per release with its
artist, month, kind, Maciej's own credited roles and the page URL (no streaming links). It is the `Plain` output format
(`config.toml`), enabled in `content/music/_index.md` and rendered by
`themes/multi-stream/layouts/music/list.txt`. The older `/music/report/` ("Artistic Activity
Report": projects, performances, per-country totals, for documenting activity in Ireland) still
exists but is `draft: true`, so it is not built.

### Release `links` front matter

- `links.youtube` is a **bare video ID**, not a URL, at album and per-track level.
- Spotify and Apple Music are bare IDs too, one key per kind: `spotify_track`,
  `spotify_album`, `spotify_artist`, `apple_music_track`, `apple_music_album`
  (also valid per track under `tracks[].links`; a track with only
  `apple_music_track` takes the album ID from the release's `apple_music_album`).
- **Track is track, release is release (2026-12-15).** Release-level `links` hold only IDs and URLs of
  the release as a whole (`*_album`, `*_playlist`, `streaming`, `bandcamp_url`, `soundcloud_url`).
  Everything about one recording lives in `tracks[].links`: `spotify_track`, `apple_music_track`,
  `itunes_track`, `tidal_track`, `youtube_music_track`, `bandcamp_track` and `youtube` (a video is a
  recording). A video-only release such as `estate` gets a one-entry `tracks:` list (`title` + `links`).
  `release-level-links.html` merges the one track's links over the release's for a one-track release
  (header, cards, JSON-LD, feeds, the YouTube thumbnail fallback); a multi-track release shows only
  its album links at release level and each track links itself. A test enforces it. Any code that
  reads a release's links directly must go through that partial, not `.Params.links`.
- The Spotify **track** ID lives on the track, `tracks[].links.spotify_track`, never at release level
  (2026-11-20). `spotify_album` stays at release level. A single has a one-entry `tracks:` list
  (`title` + `links`). `release-level-links.html` decides what the release shows: with exactly one
  track the header, cards, JSON-LD and feeds link Spotify to that track; with two or more they link
  to the album and the track section links each track. A release with fewer than two tracks has no
  track section. Spotify track links on a release's own page (header and track section) get
  `?autoplay_ok=1` (`service-link.html`, `autoplay`); nowhere else does.
- A `youtube` ID gives two service links (2026-11-20): YouTube (`youtube.com/watch?v=<id>`, its own
  `data/services/youtube.toml`) and YouTube Music, which reuses the same ID. A release with only
  `youtube_music_track` (e.g. from HyperFollow) gets YouTube Music alone. Set `youtube_music_track`
  only when the YouTube Music video differs, or `youtube_music_album` (an `OLAK5uy_…` playlist ID)
  for an album. A single stores both the track (`youtube`) and `youtube_music_album`; the track link
  wins when rendering, because it starts playing at once while the album page needs another click.
  The album is the fallback when there is no track ID.
- `instagram` is a bare reel ID.
- Qobuz, Tidal, Deezer and Amazon are IDs too (2026-12-13), built in `music-service-urls.html`:
  `qobuz_album` (e.g. `z146riu429asu`, linked as `open.qobuz.com/album/<id>`, which needs no slug),
  `tidal_album` + optional `tidal_track` (quoted numbers), `deezer_album` (quoted number),
  `amazon_music_album` (ASIN, linked on `music.amazon.com`; drop region and `?tag=`) and
  `amazon_music_playlist` (`PP0F...`, only for a release Amazon exposes as a playlist). Region
  prefixes in pasted URLs (`/us/`, `/it/`, `amazon.it`) are not stored. Only `bandcamp_url`,
  `soundcloud_url` and `streaming` (the HyperFollow page) remain full URLs, because they are
  artist-and-slug paths with no ID to build from. Tracks do not inherit these release-level IDs.
- `itunes_album` / `itunes_track` are Apple IDs (quoted strings) for the iTunes Store, a service of
  its own: presence on Apple Music does not imply presence on iTunes, so set the key only for
  releases the store lists (check with `https://itunes.apple.com/lookup?id=<id>&country=us`, which
  returns a `collectionPrice` for items on sale; pre-orders work the same way). The URL is the Apple
  Music one with `?app=itunes`, built in `music-service-urls.html`; the logo is Apple's iTunes
  Store app icon (`static/images/services/itunes.png`).
- URLs are built from the IDs in `partials/music-service-urls.html`.
- `upc` (release, quoted string) and `isrc` (a single-track release, or `tracks[].isrc`)
  are identifiers, not links. Find them without distributor access: Deezer's public API
  (`api.deezer.com/album/<id>` has `upc`; `/track/<id>` has `isrc`). A Deezer *search*
  can return the wrong artist's release; check the contributors. ISRCs from TuneCore
  and DistroKid start with `QT`/`QZ`. TuneCore's dashboard shows the ISRC as the code
  next to the track; its "Release ID" is internal, not the UPC.
- Release-page JSON-LD (`music/single.html`) emits `identifier` (UPC), `isrcCode`, and
  `sameAs` plus a `ListenAction` with one `EntryPoint` per service, from
  `partials/release-service-links.html`. Adding a service to that partial adds it to both.
- Before adding any link field, grep existing releases for that key to match its
  format.
- **Filling links from a DistroKid HyperFollow page** (`links.streaming`): fetch the page
  with a browser User-Agent and read the `data-hyperfollow-store` anchors. Spotify
  `/album/<id>` -> `spotify_album`; Apple Music `/album/<slug>/<id>` -> `apple_music_album`
  (quoted string). The HyperFollow "iTunes" button is the same link; it sets `itunes_album`
  too, the same ID; Tidal `album/<id>` -> `tidal_album`; Amazon `/gp/product/<ASIN>` ->
  `amazon_music_album: <ASIN>`; YouTube Music `watch?v=<id>` -> `youtube_music_track` (not
  `youtube`, which would add a YouTube link). Only services the page lists are set.
  Example: `content/music/loser/index.md`.

### Joining names

Any list of people or projects shown as prose (a release's `artist`, a performance's or
project's `with`, the current-projects summary) goes through `partials/join-names.html`:
"A and B", and "A, B, and C" for three or more (no comma before "and" with two). Never
`delimit … " x "` or a hand-rolled " and "; the test in `util/test_site_expectations.py`
fails on an "x" join. Lists of non-names (roles, platforms, genres) stay plain `delimit`.

### Apps

Performances are purely data-driven (`data/*.toml`). Each app is a page bundle at
`content/apps/<slug>/` (URL `/apps/<slug>/`). The page is always `_index.md` (a branch bundle),
because any app may grow child pages (`ego-destroyer` has support, privacy policy, update posts);
with `index.md` those would be mere resources. `content/apps/_index.md` cascades `outputs: [html]`,
so apps get no RSS feeds. The former TOML metadata is front
matter (`title` = name, `description`, `weight` = position; everything else under `params`:
`author`, `category`, `platforms`, `featured`, `icon`, `app_site`, `app_store`, `play_store`,
`testflight`, `license`) and the Markdown body is the app's own text. All use `layout: app`
(`_default/app.html`: testflight banner, text or description, store links, child pages) and
`excludeFromRSS: true`. `/apps/`, the homepage and the JSON-LD read them through
`partials/apps-list.html` / `app-data.html`, which flatten a page into a dict and add `page_url`
when the body is non-empty. A card links to `page_url` if set, else straight to `app_site`.
There are 9 apps (`task-compass`, `ego-destroyer`, `roadlapse`, `sunrise-watch`, `icantstart`,
`whatsapp-archive`, `phpbb3-static`, `podcast-gen`, `task-sync-kotlin`) across iOS, macOS,
Android, Web, Linux and Windows. `task-sync-kotlin` is not an app but a suite of five Kotlin
libraries; its page just describes it and lists the repositories. The old top-level URLs
(`/ego-destroyer/…`, `/time-feel/…`, `/task-sync-kotlin/`) are kept as `aliases`; do not remove them.

### Collaborator projects

Content pages at `content/music/projects/<slug>/_index.md`, `type: "music-project"`.
`params.key` is the slug, matched against performances' and releases' `project`
field. Optional: `params.country`, `start_year`, `end_year`, `url`, `with` (list
of collaborator names), `image` (a file in the project's folder). The project card thumbnail on
`/music/projects/` is that `image`, else the cover of the newest release with one, else the waveform
placeholder. The project's own page shows that `image` (only the project's own, no fallback) beside the
text in the same cover layout as a release page. The page `title` is the display name (no separate `name`);
the Markdown body is the description (not a `description` field). `params.roles`
is deliberately not tracked; it is inferable from release credits. Templates read
these pages via `$.Site.GetPage (printf "/music/projects/%s" $key)`. There is no
`data/projects/` any more and no `hugo.Data.projects`.

## Third-party players and cookies

No third-party player sets cookies on the site.

- Spotify, Apple Music, YouTube Music, Bandcamp, SoundCloud and Instagram are
  plain links, never iframes.
- The only embeds are YouTube players from `youtube-nocookie.com`: the built-in
  `{{< youtube >}}` shortcode used in Jogger via `privacy.youtube.privacyEnhanced` in `config.toml`. Release pages no longer embed
  a player (2026-10-24); they always show the album artwork, and YouTube is a service link.
- `util/test_site_expectations.py` fails on any other iframe.
- The `{{< listen >}}` shortcode (`layouts/shortcodes/listen.html`) renders link
  buttons using the same keys as release `links` front matter
  (e.g. `{{< listen bandcamp_url="…" title="…" >}}`,
  `{{< listen instagram="REEL_ID" >}}`). It and the release RSS feed share
  `partials/listen-links.html`.
- Release RSS items end with "Listen on …" links (release-level, then per track).
- Link buttons (`.listen-links a`, `.streaming-link a`, `.instagram-link a`) are
  accent-blue pills in `main.css`.

## Service links: one list, one renderer

Every place that shows a release's services builds them from the same data and renders them
with the same HTML; each place sizes the logos with its own CSS.

### `data/services/<key>.toml`: the services and how each looks

One file per service (the key is the file name, and the `service_key` of its `/music/<service>/` list):

```toml
name = "Qobuz"          # what readers call it: hover title, image alt, labels
order = 70              # display order everywhere; lower first, unique integers (gaps of 10)
effect = "glow"         # "glow", "outline", "aura" or "none" (see below)

[icon]
light = "/images/services/qobuz.svg"   # under static/; the same file twice when one works on both
dark = "/images/services/qobuz.svg"
```

- `effect` is a dark-theme light around the logo (the light theme shows none):
  - `glow`: a soft white halo, for logos that are dark against the page (Tidal, Qobuz).
  - `outline`: a thin white edge instead of a halo.
  - `aura`: for bright logos; a faint, blurred copy of the logo behind it, so it glows in its own
    colours. `service-icon.html` wraps the image in `<span class="service-aura" style="--aura:
    url(<dark icon>)">` and the CSS blurs that into a `::before`. The "Listen on" pills skip it.
  - `none`: no effect.
  `glow` and `outline` are drawn with `drop-shadow` (class `service-icon-<effect>` on the `<img>`),
  which follows the logo's own rounded outline where a `box-shadow` would draw its square box.
- `partials/service-registry.html` reads the directory, sorted by `order`. To add a service: add
  its file, give its links a URL in `release-services.html`, and add a test key. A test checks that
  every file has a name, a unique order, a known effect and existing icon files.
- The release page also gives its cover a glow on the dark theme, and the share button the same
  glow plus a black outline around its icon. The cover glow (`.cover-backdrop`) is one self-contained
  inline SVG, `partials/cover-glow.html`: the cover file as an `<image>` with a filter defined in the
  same SVG (blur sigma 90, saturation, brightness, then grain laid on with `feBlend overlay` and clipped
  to the blur); the CSS (dark theme only) just places it at exactly the cover's box with
  `overflow: visible`, at 0.5 opacity, behind the cover, and the cover image casts a `box-shadow` onto it
  (dark theme only). Lessons (2026-11-09): a CSS `filter: url(#id)`
  pointing into a separate SVG rendered nothing in Safari and Chrome; and a constant subtracted per
  pixel (`feComposite` arithmetic `k4`) erased the soft outer edge of the blur, so the glow was tiny
  and dim. A box taller than the cover makes the halo uneven. The header is 50% transparent so the glow
  shows through it. To test dark-theme CSS without an OS switch, take a copy of the page and CSS with
  `prefers-color-scheme: dark` replaced by `all` and screenshot it in headless Chrome.

### Partials

- `partials/release-services.html` turns a `links` map into the list of `{key, name, url}` for the
  services it reaches, in `order`. `release-service-links.html` (JSON-LD, without Instagram) and
  `listen-links.html` (the `listen` shortcode and the feeds) are filters over it.
- `partials/service-link.html` renders one link: the logo (name as the hover title and the image
  alt), optionally with a visible label (`"Listen on %s"`, `"%s"`). A service without a logo shows
  its name as text. `partials/service-icon.html` looks up the logo and effect class in the data.
- `partials/release-links.html` holds every link rule for a release (release page header and cards
  both read it), returning `services`, `presave`, `button` and `unreleased`:
  - `links.streaming` is the HyperFollow page. Before the release date it is the Presave chip on a card
    (`presave-chip.html`) and the one header button ("Pre-save") on the release page, never both on the
    page. After the date the button appears only when the release has no service icons at all
    ("Listen now" as a fallback), and the chip is gone.
  - `apple_music_album` and `itunes_album` are the same Apple ID; `itunes_album` is set only when the
    release can be pre-ordered on iTunes. Before the release date a card shows iTunes if it is set and
    never Apple Music; the release page keeps both.
  - "Unreleased" is decided at build time, so the chip, the button and the card's Apple links change on
    the first deploy after the date (the button label and the card overlay flip in the browser at once).
- Users: the release page (`.music-quick-links`, icons only), cards (`.music-preview-services`),
  per-track and "Listen" pills (`.streaming-link`, logo + "Listen on X"), and the homepage artist
  profiles (`music-presence.html`, `.social a.text-icon`, logo + name).
- The share button on release pages shows a chain link (copy), the share icon where the device has
  `navigator.share` (`.can-share`), and a check mark for 1.5 s after copying (`.copied`).

## Per-service song lists

`/music/spotify/`, `/music/apple/`, `/music/youtube/`, `/music/qobuz/` and `/music/itunes/` are reverse-chronological
lists of releases with a direct link on that service.
On desktop (`min-width: 1024px`) the list is a two-column grid, filled left to right.

- Content pages (`content/music/{spotify,apple,youtube,qobuz,itunes}.md`) with
  `layout: streaming` (`themes/multi-stream/layouts/music/streaming.html`).
- Front matter `service_key` (`spotify` / `apple_music` / `youtube_music` / `qobuz` / `itunes`) picks
  the service; `title` is the service name, from which the page title
  ("Maciej Bliziński: Music on Spotify") and breadcrumb are composed.
- The page `<h1>` is "On <Service>". Each entry is a row: release artwork thumbnail
  (same Hugo-resized cover as the homepage preview cards) with the service logo, or
  a generic external-link icon, in its top right corner (3px inset); then the song title linking to
  the service (external-link icon after it) with "by artist · Mon Year" beneath
  (the date links to the release page). Artwork and title both open the service.
- Service logos come from `data/services/<key>.toml` (see "Service links"), keyed by `service_key`.
  They are rendered by `partials/service-icon.html` (`<picture>` when `light` and `dark` differ,
  as for SoundCloud), which the per-service lists, release-page link buttons and homepage/`/music/`
  preview cards all use. A service without a logo gets the generic icon (the name on release
  pages, none on cards).
- Per release: if any `tracks[]` has an ID for the service, each such track is
  listed; otherwise the release-level ID is used. Artist-only Spotify links,
  future-dated and draft releases are skipped. Logic lives in
  `partials/streaming-items.html`.
- Each page has its own RSS feed (`/music/<service>/index.xml`): front matter
  `outputs: [html, rss]` plus `layouts/music/streaming.rss.xml`, which reuses
  `streaming-items.html`. Item `<link>` is the release page; the description holds
  the "Listen on <service>" link. A new service page needs the `outputs` line.
- Adding a service means: a `data/services/<key>.toml` file (name, order, icon), a new content
  page, and its URL in `release-services.html` (derived from an ID in `music-service-urls.html`
  when the service has IDs rather than full URLs).

## Theme

`themes/multi-stream/` (custom), `theme = "multi-stream"` in `config.toml`. A plain
directory, not a submodule. `themes/musician/` is an empty leftover and can be
ignored or deleted. `hugo-split-theme` is gone. Project-level `layouts/` overrides
theme templates (standard Hugo lookup order).

## Jogger blog

- 173 posts in `content/jogger/`, Polish, dating back to 2001.
- Front matter is a mix of TOML (`+++`) and YAML (`---`): roughly 94 / 79. A
  migration in progress; tools touching Jogger front matter must handle both.
- Permalink pattern `/jogger/:year/:contentbasename/`.
- Excluded from the homepage (language separation); appears only on `/jogger/`.

## Homepage layout

Three columns at ≥1024px (`grid-template-columns: 1fr 1fr 1fr`), stacked on
mobile/tablet (tablet order: Music, Apps, Bio):

- **Music**: latest 3 releases, same preview card as `/music/`.
- **Apps**: featured apps and latest update posts.
- **Bio**: bio summary plus a nested "Blog" list (latest 2 posts from `/blog/`,
  the English blog, distinct from Jogger).

## Deployment

Production: `atemoia.blizinski.pl:www/blizin.ski` via rsync (755 dirs, 644 files).
Preview configuration is in `private_cfg.sh` (gitignored).

## URL preservation

About 93 aliases are kept via `aliases:` / `aliases =` in front matter across
content files.

## CSS

`themes/multi-stream/assets/css/main.css` is hand-written, no framework.
Mobile-first with three canonical breakpoints: phones (`max-width: 767px`),
tablet (`768px`–`1023px`), desktop (`min-width: 1024px`). The genres grid
(`.genres-grid`) uses its own `640px` breakpoint tied to its column math; the projects grid
fits up to 3 columns of cards at least 360px wide, with no breakpoint. See `Docs/2025-11-12-multi-stream-theme.md` ("CSS Architecture")
for the reasoning: fluid `.container`, gap-based list spacing, and why rules for
one selector stay co-located.
