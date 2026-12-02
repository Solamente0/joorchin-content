<!-- tools/content/content-readme.md — source of the README.md that `make content-stage` writes into the public content repo (Solamente0/joorchin-content) -->
# joorchin-content

Static files for the **Joorchin** (جورچین) word-puzzle app: remote config, mirror list and extra level packs.
There is no server: the app downloads these files through jsDelivr (and GitHub raw as a fallback) and works fully
offline without them.

**Do not edit this repo by hand.** It is generated from the app repository (`make content-stage`, validated by
`make content-publish-dry`). The format of every file is documented in the app repo: `docs/REMOTE_JSON.md`.

## Layout

```
config.json            update gate, economy overrides, ads cadence, kill switches, pack index (sha256 per pack)
links.json             ordered mirror list + privacy / support / store / rate links
packs/<id>.v<N>.json   one level pack per file; never edited after publishing (bump N instead)
README.md              this file
```

## Mirrors (tried in this order)

1. `https://cdn.jsdelivr.net/gh/Solamente0/joorchin-content@main/`
2. `https://fastly.jsdelivr.net/gh/Solamente0/joorchin-content@main/`
3. `https://gcore.jsdelivr.net/gh/Solamente0/joorchin-content@main/`
4. `https://raw.githubusercontent.com/Solamente0/joorchin-content/main/`

## After pushing

jsDelivr caches `@main` URLs, so purge the two mutable files (pack files are versioned and need no purge):

```sh
curl -s https://purge.jsdelivr.net/gh/Solamente0/joorchin-content@main/config.json
curl -s https://purge.jsdelivr.net/gh/Solamente0/joorchin-content@main/links.json
```

Publish a new pack file **before** the `config.json` that references it. Raising `update.minBuild` is only safe after
the new app build is live in all three stores (Google Play, Cafe Bazaar, Myket); `make content-publish-dry` refuses a
`minBuild`/`latestBuild` above the app's pubspec build + 2 (typo guard). If a bad force flag went live, fix it, restage, push and
purge `config.json` at once (command above); players are freed when their CDN copy refreshes.

## Safety

Everything here is public. Never add secrets, keys or personal data. Protect this repo with 2FA and branch protection:
`config.json` is trusted through HTTPS and this repo's access control: this repo is the root of trust. The pack SHA-256
lives in `config.json` itself, so it detects corruption but adds no independent integrity.
