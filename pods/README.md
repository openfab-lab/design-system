# pods — what /srv/syntonie-pods mounts

`compose.override.yml` mounts `../skins/syntonie/skin.css` and `../tokens/fonts/` over the image's
generic "pod" skin on pod.syntonie.be (solid-css-overlay 7.3.0-12). Same pattern as
[mapsofmaking/design-system](https://github.com/mapsofmaking/design-system) `pods/`.

## Turning it on

Once this is on `main` (the VPS checkout tracks `main`). In `/srv/syntonie-pods/instance-template/.env`, replace the `COMPOSE_FILE` line and add
`DESIGN_SYSTEM` (the Oxigraph override already there stays):

```sh
COMPOSE_FILE=compose.yml:/srv/openfab-design-system/pods/compose.override.yml:/srv/gateway/pods/oxigraph.override.yml
DESIGN_SYSTEM=/srv/openfab-design-system
```

Then:

```sh
sudo git -C /srv/openfab-design-system pull
test -f /srv/openfab-design-system/skins/syntonie/skin.css &&
cd /srv/syntonie-pods/instance-template && docker compose up -d --force-recreate css
```

Pull before `up`: a missing skin.css would be mounted as an empty directory, which means no skin at all. The checkout belongs to root, hence `sudo` for the pull. `--force-recreate` because a plain
`up -d` keeps the container and the files from before. CSS takes about two minutes to listen again
(healthcheck `start_period: 180s`). Undo: put the old `COMPOSE_FILE` line back and run the same
`up` command.

## A change of look

A commit here, then the same pull and `up -d --force-recreate css`. No image is rebuilt.

## Not here yet

- `welcome/index.html`: Syntonie's own welcome page. Until then the image's stock one shows, in
  Syntonie's colours.
- `pod/README.md.hbs` (a new pod's README) and `instance.json` (more reserved pod names).

The files solid-css-overlay lets an instance replace: its `overlay-template/compose.override.yml`.
