# skins/kit — OpenFab on solid-kit's slots

`skin.css` maps `../../tokens/tokens.css` (themes `openfab-light`, `openfab-dark`) onto the slots
solid-kit's `src/styles/core.css` declares, for every image built on the kit: solid-pad, and later
the pods and the backoffice. Check it with solid-kit's `npm run audit -- --skin skins/kit/skin.css`
(or solid-pad's `node scripts/audit-skin.mjs skins/kit/skin.css`): 57 checks pass, 2026-12-05.

- Accent is `accent-text` #B81F14, not the brand red #DA291C (3.8:1 on room: never text, never a
  control outline).
- Corners square everywhere.
- Fonts: `../../tokens/fonts/`, mounted by each image at `fonts/skin/` beside its styles.

Open: the wall (dark left band on desktop) has no kit slot. Asked for, not overridden (ADR 011).
