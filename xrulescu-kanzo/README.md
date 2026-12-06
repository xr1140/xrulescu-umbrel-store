# Kanzo for the XRulescu Umbrel Store

This is the Kanzo package for
[`xr1140/xrulescu-umbrel-store`](https://github.com/xr1140/xrulescu-umbrel-store),
kept in the same shape as the store: the app and all of its build assets live in
one directory.

- App id: `xrulescu-kanzo`
- Board: `http://umbrel.local:4290` (public port; Kanzo listens on 4242 inside
  its container)
- Data: `~/umbrel/app-data/xrulescu-kanzo/data` — `config.toml`, `kanzo.db`,
  attached images; included in Umbrel backups
- Image: `ghcr.io/xr1140/kanzo-umbrel:0.4.4`, built for amd64 and arm64
- Widgets: global Todo/Doing/Review/Done counts, and the top 3 projects by open work with Todo/Doing/Review rows
- Updates: through the Umbrel store. Kanzo's self-update is disabled on purpose.

Targets **umbrelOS 1.7.3** on a Raspberry Pi 5 (arm64). The same image builds
for amd64, and the package is installed and running on a Pi 5.

## Layout

```
umbrel-app-store.yml
xrulescu-kanzo/
  README.md
  umbrel-app.yml
  docker-compose.yml
  data/.gitkeep
  build/
    Dockerfile
    entrypoint.sh
    upstream.env                  pinned upstream release + SHA-256
    patches/0001-...patch         reverse-proxy support
    patches/0002-...patch         the two /api/widget endpoints
    scripts/fetch-source.sh       download + verify the source
    scripts/build-local.sh        build for this machine
    scripts/build-local.ps1       the same for Windows
    .gitignore                    ignores build/.build
.github/workflows/build-kanzo-image.yml   builds, pushes, pins the digest
.github/workflows/check-kanzo-upstream.yml  opens the update PR
.github/workflows/smoke-kanzo.yml        tests the published image
```

The only root-level addition for this app is the GitHub workflows. Everything
else lives under `xrulescu-kanzo/`, like the other apps in the store.

## Installing

The image is built and public. The current build is `0.4.4` (Kanzo 0.4.3),
pinned to
`sha256:41b46f8e12e687513ab5b56c6d6d4de2ffd6d9bd7a662099036eb88f1725dbc4`
and contains `linux/amd64` and `linux/arm64`.

Refresh **XRulescu's Umbrel Store** in Umbrel, install **Kanzo**, and open
`http://umbrel.local:4290`.

If you rebuild from scratch, the **Build and publish Kanzo for Umbrel** action
pushes the image and commits its digest into
`xrulescu-kanzo/docker-compose.yml`. Keep the GHCR package public (GitHub →
your profile → **Packages** → `kanzo-umbrel` → **Package settings**), otherwise
Umbrel cannot pull it anonymously.

If the action cannot push, enable **Settings → Actions → General → Workflow
permissions → Read and write**. If the digest commit did not happen, copy the
digest from the action summary into the `image:` line of
`xrulescu-kanzo/docker-compose.yml`.

## The patches

Umbrel's app proxy is transparent: it forwards the browser's `Host`
(`umbrel.local:4290`) to the container unchanged. Kanzo's DNS-rebinding guard
accepts only `localhost`, IP literals, and the host's own names, and only on
Kanzo's own port — so without help every proxied request gets:

```
403 kanzo does not answer requests from other sites
```

`xrulescu-kanzo/build/patches/0001-trust-reverse-proxy.patch` adds
`KANZO_TRUST_PROXY=1`:

- the Host check accepts the proxy's Host;
- an `Origin` header is accepted when its authority matches that Host, over
  `http` or `https` (Umbrel 2.x can serve apps over HTTPS);
- anything else is still refused, so a page on another site cannot drive the
  API.

It is enabled only in the app's compose file, where Umbrel's proxy is the only
way in.

`0002-umbrel-widget.patch` adds two endpoints:

- `GET /api/widget` — Todo/Doing/Review/Done counts for the `four-stats` widget;
- `GET /api/widget/projects` — the top 3 projects by open work, each with
  Todo/Doing/Review counts, for the `list` widget.

Umbrel fetches both server-side from the container, outside its app proxy.

Both patches apply to Kanzo 0.4.3's `src/web.rs`. The Dockerfile applies every
`patches/*.patch` in order.

## Updating Kanzo

`KANZO_VERSION` is the upstream Kanzo release the image is built from;
`KANZO_PACKAGE_VERSION` is the Umbrel package and image version. Release PRs
set the package version but leave `version` in `xrulescu-kanzo/umbrel-app.yml`
at the previous release: the workflow bumps it in the same commit that pins the
image digest, so the store never offers a version whose image is not ready.

1. Set the new release in `xrulescu-kanzo/build/upstream.env` —
   `KANZO_VERSION`, `KANZO_PACKAGE_VERSION`, `KANZO_SOURCE_URL`,
   `KANZO_SOURCE_SHA256`.
2. Refresh `releaseNotes` and the store README table. Do not change the manifest
   `version`; the workflow does.
3. Run `bash xrulescu-kanzo/build/scripts/fetch-source.sh` and try the build
   locally; if upstream changed `src/web.rs`, refresh the patches.
4. Push. The action builds the new image, pins its digest, and bumps the
   manifest `version` in one commit. Umbrel then offers the update.

The image tag in `xrulescu-kanzo/docker-compose.yml` is rewritten by the
workflow, so it does not need a manual edit.

## Build and test locally

Linux, macOS, or WSL with Docker:

```sh
bash xrulescu-kanzo/build/scripts/fetch-source.sh
docker buildx build --load \
  --platform linux/amd64 \
  --build-arg KANZO_VERSION=0.4.3 \
  -f xrulescu-kanzo/build/Dockerfile \
  -t kanzo-umbrel:dev \
  xrulescu-kanzo/build

docker run --rm -p 4290:4242 -v kanzo-dev:/data kanzo-umbrel:dev
```

On Windows, `pwsh -File xrulescu-kanzo/build/scripts/build-local.ps1` downloads,
verifies and builds in one step.

After each successful image build, `smoke-kanzo.yml` pulls the pinned digest and
checks the proxy Host, Origin rejection, project creation, the widget JSON and
MCP initialize against the real container. It does not rebuild the image.

Open <http://127.0.0.1:4290>. To prove the proxy path works, send the Host
Umbrel would send:

```sh
curl -H 'Host: umbrel.local:4290' http://127.0.0.1:4290/api/ping   # kanzo
```

## Notes and limitations

- **Share / Join inside the board** is inactive in this package. Kanzo always
  listens inside its container, and Umbrel publishes it. The panel therefore
  says "Only the computer with the board can change this"; use Umbrel's URL.
- **Agents and MCP**: package 0.3.1 publishes Kanzo's MCP server directly at
  `http://<pi-ip>:4242/mcp`, and `kanzo join <pi-ip>:4242` works. **That port
  has no authentication** — keep it on a trusted network or reach it over a VPN
  (Tailscale, WireGuard). The board UI on 4290 stays behind Umbrel's login.

  ```sh
  claude mcp add --transport http --scope user kanzo http://<pi-ip>:4242/mcp
  opencode mcp add kanzo --global --url http://<pi-ip>:4242/mcp
  ```
- **Sync** works over an HTTPS remote with a token in the URL
  (`https://user:token@github.com/you/kanzo-data`). `git` is in the image, but
  there is no SSH client, so SSH remotes do not work.
- **No self-update**: the image has no `curl`, so Kanzo does not offer its own
  updater. Updates come from the store.
- **Umbrel 2.x** reads the same manifest. This package has no `storage:` field
  (introduced for umbrelOS 2 data relocation), so the data folder stays in the
  default location.

## Backups

On each start, if `kanzo.db` changed since the newest backup, the entrypoint
writes a tarball under `/data/backups/` and keeps the newest 5. It includes
`config.toml`, the database and journal, images and the `network` state.
`backupIgnore` keeps those tarballs out of Umbrel's own backups.

To restore, stop Kanzo in Umbrel, extract the tarball into
`~/umbrel/app-data/xrulescu-kanzo/data`, and start it again.

## Security

The Kanzo board has no accounts. This package keeps it behind Umbrel's login,
does not publish any port of the Kanzo container, and enables
`KANZO_TRUST_PROXY` only because a proxy fronts it. If you publish port 4242 as
described above, anyone who can reach it can read and change the board,
including its MCP endpoint.

## License

Kanzo is created by [Emanuele Micheletti](https://github.com/emanuele-em) and
licensed under [AGPL-3.0](https://github.com/emanuele-em/kanzo/blob/main/LICENSE).
This image redistributes a patched build. The corresponding source is the
upstream release tarball pinned in
`xrulescu-kanzo/build/upstream.env` (URL and SHA-256) plus the patch in
`xrulescu-kanzo/build/patches/`; `xrulescu-kanzo/build/scripts/fetch-source.sh`
reproduces it exactly. Keep the store public so that source stays available.
