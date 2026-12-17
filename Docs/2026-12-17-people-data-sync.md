# People data: profile URLs and the presskit sync

Collaborators appear in JSON-LD as `Person` nodes on `/music/credits/` (`jsonld/credits-people.html`)
and as `MusicGroup` on project pages (`jsonld/music-project.html`). So that search engines and
assistants can tell them from namesakes, those nodes carry `sameAs` profile URLs.

## Where the data comes from

| File | Written by | Holds |
| --- | --- | --- |
| `config.toml` `[params.social]`, `[params.music]` | hand | the site owner's own profiles (`jsonld/person-sameas.html`) |
| `data/people_presskit.toml` | `util/sync_people.py` (generated, do not edit) | collaborators the presskit knows |
| `data/people.toml` | hand | collaborators the presskit lacks (for example Dorota Konchevska) |

`jsonld/person-profiles.html` merges the last two by key and returns an empty list for anyone
without an entry, so callers leave `sameAs` out for them (Paolo Cignatta, for example).

The presskit (`fansor/presskit/web/data/artists/<slug>/base.toml`) is the source of truth for who a
collaborator is. `util/sync_people.py` reads it and writes `data/people_presskit.toml`, keyed by the
credits-page anchor (the name, lower-cased and hyphenated) because the presskit slug (`gaia`) is not
the anchor (`gaia-marenghi`), which is a public `@id` and must not change. The presskit slug is kept
as `key`.

```bash
/opt/homebrew/bin/python3 util/sync_people.py          # rewrite data/people_presskit.toml
/opt/homebrew/bin/python3 util/sync_people.py --check  # exit 1 if it is out of date
```

It needs Python 3.11+ (`tomllib`) or the `toml` package. The presskit location is `--presskit`,
else `$PRESSKIT_ARTISTS_DIR`, else `~/src/fansor/presskit/web/data/artists`. The test suite checks
the generated file is current and skips when the presskit or a TOML reader is missing.

## Which presskit fields become URLs

- Expanded from a handle: `instagram`, `facebook`, `tiktok`.
- Used verbatim when they are full URLs: `website`, `youtube`, `musicbrainz`, `discogs`,
  `wikidata`, `spotify`, `apple_music`, `deezer`, `bandcamp`.
- `same_as = [...]`: any other URLs.
- A bare `youtube = "Name"` is skipped: it could be a handle, a custom URL or a legacy user name.
- The owner (`maciej`) is skipped; his links come from `config.toml`.

To get a collaborator's MusicBrainz, Spotify or Apple Music page into the site, add the full URL to
their presskit `base.toml` and run the script.

## Not done: credits consistency

Comparing presskit kit credits with site release credits was prototyped and is too noisy to turn
into a check yet. The vocabularies differ (`synthesiser` / `synthesizers`, `keys` / `keyboards`,
`music` / `composer`), the presskit credits the writers of covers while the site does not, and
the presskit has `Main artist`. A useful check needs a role normalisation table first; the
presskit's `roles.toml` (with its `legacy` spellings) is the natural source.
