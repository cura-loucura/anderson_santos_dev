# anderson-santos.dev

Static site served by GitHub Pages from the repo root (`CNAME` → anderson-santos.dev).
Each app gets a folder under `app/<AppName>/` with `index.html`, `privacy/`, `support/`, and `assets/`.

## App icons

Icons are **generated, never hand-edited**. The source of truth is the Icon Composer
`.icon` package in the app's own repo — the `.png` in `assets/` here is a render of it.
If an icon looks stale, re-render it; don't touch the PNG directly.

Render with `ictool`, which ships inside Xcode:

```sh
ICTOOL="/Applications/Xcode.app/Contents/Applications/Icon Composer.app/Contents/Executables/ictool"

"$ICTOOL" <source>.icon \
  --export-image --output-file /tmp/icon.png \
  --platform iOS --rendition Default --width 1024 --height 1024 --scale 1

sips -Z 512 /tmp/icon.png --out /tmp/icon-512.png
pngquant --quality=75-95 --speed 1 --force --output app/<AppName>/assets/icon.png /tmp/icon-512.png
```

- **Platform `iOS`** is what we want: it renders the *square* idiom, matching the App Store
  and home screen. `watchOS` renders the round idiom (different layout — the `.icon` carries
  separate position/scale specializations per idiom), so it is not interchangeable.
- **512×512** is the site convention. The icon is displayed at 200px (400px @2x) in the
  landing hero and also serves as the favicon, `og:image`, `twitter:image`, and JSON-LD
  `image`, so one file covers every reference — updating `assets/icon.png` updates all of them.
- **pngquant** keeps the file around 45 KB. The 1024px raw render is ~2.5 MB and the
  unquantized 512px is ~220 KB, both too heavy for a favicon/og asset. Check the result
  visually — the gradients can band if quality is pushed lower.

### Sources

| Site folder | `.icon` source |
| --- | --- |
| `app/JourDo` | `~/Projects/apps/jourdo/assets/jourdo.icon` |
| `app/AnonymFish` | `~/Projects/apps/AnonymFish/` — package exists, exact one unconfirmed |
| `app/TickMeOff` | `~/Projects/apps/TickMeOff/Assets/` — several candidates, unconfirmed |
| `app/Transloaded` | `~/Projects/apps/Transloaded/` — several candidates, unconfirmed |

Confirm the source with Anderson before re-rendering an unconfirmed one, then record it here.
