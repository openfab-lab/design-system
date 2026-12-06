# OpenFab — design system

OpenFab's look, in one place. Every OpenFab surface built on solid-kit takes its look from here:
the collective pad first, then the pods and the backoffice. Nothing else is a source
(solid-kit ADR 011, same pattern as [mapsofmaking/design-system](https://github.com/mapsofmaking/design-system)).

Kept in sync with the claude.ai design system for OpenFab
(artifact `XcB5e3NwrE1d2Jp8bt5pQ5`).

| Path | What | Who reads it |
|---|---|---|
| `tokens/tokens.json`, `tokens/tokens.css` | the Trame tokens (`room`, `ink`, `accent-text`, `wall`, ...), themes `openfab-light` / `openfab-dark` (Syntonie and Politype themes ride along: one Trame) | surfaces that import tokens directly (forms, landing) |
| `tokens/fonts/` | Atkinson Hyperlegible 400/400i/700, Spectral 700 (SIL OFL 1.1) | the skin, through each image's `fonts/skin/` mount |
| `skins/kit/skin.css` | OpenFab (`openfab-*`) mapped onto solid-kit's slots | the pad (`pad/`), later OpenFab's other images built on solid-kit |
| `skins/syntonie/skin.css` | Syntonie (`syntonie-*`) mapped onto solid-kit's slots | the pod server pod.syntonie.be (`pods/`) |
| `pad/` | what the collective pad ([solid-pad](https://github.com/nicolasdb/solid-pad)) mounts: `compose.override.yml` | `/srv/pad-<collective>` |
| `pods/` | what the pod server pod.syntonie.be (solid-css-overlay) mounts: `compose.override.yml` (the Syntonie skin and its fonts); `README.md` gives the `.env` lines | `/srv/syntonie-pods` |

## The rules

- **Change a value here first.** The claude.ai design system and the skin follow. A value changed
  in an app's own CSS is drift, and the next sync overwrites it.
- **The kit's slot set is the contract** with the images. `skins/kit/skin.css` fills the
  complete set in every theme it offers and passes the kit's audit.
- **No secrets.** What a function mounts from here is public: this repo is.

## On the VPS

One checkout, beside the functions that use it:

```sh
git clone https://github.com/openfab-lab/design-system /srv/openfab-design-system
```

Each function points its compose at its folder here, in its own git-ignored `.env` (the folder's
override says which lines). **A change of look** is a commit here, then `git pull` in
`/srv/openfab-design-system` and `docker compose up -d --force-recreate` in each function's
folder. No image is rebuilt.

## Sync with the artifact

`tokens/tokens.json` is the artifact's `project/ds/trame-trinity/tokens.json`, byte for byte.
`tokens/tokens.css` is its `project/trame-tokens.css`, plus the `@font-face` rules and `--err`.
Last compared 2026-12-06 (artifact version `1796489402-4ff2`): every colour equal; the artifact
added the spacing tokens (`space-xs`, `space-s`, `u3`, `u4`) and `radius-none`.

## Where it came from

`tokens/` was taken on 2026-12-05 from `openfab-lab/syntonie`
`services/inscription/www/trame.css` (members.syntonie.be form), itself from the claude.ai design
system "Trame Trinity" and the canvas "Trame Syntonie, OpenFab, Politype".

## Not here yet

- Syne Mono (etymology), and its licence.
- `--err` (form errors) is used here but not yet in the artifact's `tokens.json`.
- `pods/welcome/`: Syntonie's own welcome page for pod.syntonie.be.
- `backoffice/`: the Syntonie backoffice still shows the kit's default look.
