# skins/syntonie — Syntonie on solid-kit's slots

`skin.css` maps `../../tokens/tokens.css` (themes `syntonie-light`, `syntonie-dark`) onto the slots
solid-kit's `src/styles/core.css` declares, the same way `../kit/skin.css` does for OpenFab. First
reader: the pod server, pod.syntonie.be (`../../pods/`). Check it with solid-pad's
`node scripts/audit-skin.mjs skins/syntonie/skin.css` (or solid-kit's `npm run audit -- --skin`):
57 checks pass, 2026-12-06.

- Accent is `accent-text` #A85508 (5.0:1 on room), not the brand orange #E8831A (2.6:1: never text,
  never a control outline). In the dark theme the orange itself is the accent text.
- Warn is ochre, so it does not read as the accent.
- Corners square where the image reads radius from the skin. The pods keep 2-4px: solid-css-overlay
  sets `--radius-*` in its `main.css`, after the skin (to ask for as a slot). Fonts: `../../tokens/fonts/`, mounted by each image at `fonts/skin/`.

The wall, the dot motif and the etymology font (Syne Mono) are **optional slots** at the end of
`skin.css` (proposed 2026-12-06), read by solid-ui pages only; see ../kit/README.md. Whether
solid-kit adopts them as kit slots is still open (ADR 011).
