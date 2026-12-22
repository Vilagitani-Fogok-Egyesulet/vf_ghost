# Ghost image with our patches

`docker-compose.yml` builds Ghost from `ghost/Dockerfile`: the official `ghost:<version>-alpine` image plus the patches in
`ghost/patches/`, applied to `/var/lib/ghost/versions/<version>/` when the image is built. The version is pinned there.

| Patch | What |
|---|---|
| `email-font-size.patch` | Newsletter body text smaller: 16 px on desktop (Ghost: 17 px sans-serif / 18 px serif), 15 px on phones (Ghost: 16 px). File: `core/server/services/email-service/email-templates/partials/styles.hbs` |

**New patch:** copy the file out of the running container (`docker compose cp ghost:/var/lib/ghost/current/<path> …`),
edit it, `diff -u a/<path> b/<path> > ghost/patches/<name>.patch` (paths relative to the version folder), rebuild.

**Upgrading Ghost:** set `GHOST_TAG` in `ghost/Dockerfile` (back up first), then on each server
`git pull && docker compose build ghost && docker compose up -d ghost`. If a patch doesn't apply, the build fails and the
running Ghost is untouched: remake the patch against the new version's file. Ghost's database migrations run on start, as before.
