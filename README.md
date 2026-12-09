# Entrapment content

Content updates for the Entrapment app: which worlds are open, extra levels, new worlds and
costumes, published without a new app build. Phones fetch `catalog.v1.json` from this site
(GitHub Pages) and use it only if `catalog.v1.json.sig` matches the app's signing key.

- `catalog.v1.json`: the update (format in the app repo, `docs/CONTENT.md`).
- `catalog.v1.json.sig`: its signature. Never edit by hand.
- `art/`: world banners. `models/`: costume pieces (USDZ).

To publish, from the app repo:

```sh
swift run --package-path Tools/catalog-tool catalog-tool seal /path/to/entrampment-content
```

then commit and push here. Phones see it within about 10 minutes of their next check.
