# Our Ghost image: the official one + small patches to Ghost core (ghost/patches/*.patch, applied in name order).
# The version is pinned on purpose: patches are made against exactly this Ghost. To upgrade, change GHOST_TAG,
# rebuild (`docker compose build ghost`): a patch that no longer fits stops the build. See ghost/README.md.
ARG GHOST_TAG=6.73.0-alpine
FROM ghost:${GHOST_TAG}
COPY patches/ /tmp/vf-patches/
RUN set -e; apk add --no-cache --virtual .vf-patch patch; cd "/var/lib/ghost/versions/$GHOST_VERSION"; \
    for p in /tmp/vf-patches/*.patch; do echo "applying $p"; patch -p1 -N < "$p"; done; \
    apk del .vf-patch; rm -rf /tmp/vf-patches
