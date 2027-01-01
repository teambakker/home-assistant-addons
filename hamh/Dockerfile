# Home Assistant builds this on the host itself (config.yaml has no image key),
# so no registry, no pull credential and nothing to publish.
#
# HAMH_REF picks what gets built from teambakker/home-assistant-matter-hub:
# a branch, a tag or a full commit hash. Change the default and bump `version`
# in config.yaml so Supervisor offers the rebuild. Supervisor passes only its own
# build args, so this default is what an install gets.
ARG NODE_VERSION="24"
ARG HAMH_REF="6d59418a6b63a9e12772d09a1385963eb95151d0"
ARG HAMH_REPO="https://github.com/teambakker/home-assistant-matter-hub.git"

# Stage 1: fetch the source at the ref and build package.tgz the way upstream's
# release workflow does (pnpm install --frozen-lockfile, pnpm run build; the
# app's postbuild step runs `pnpm pack` into package.tgz).
FROM node:${NODE_VERSION}-alpine AS build
ARG HAMH_REF
ARG HAMH_REPO
ARG PACKAGE_VERSION="fork"
RUN apk add --no-cache git
RUN corepack enable
WORKDIR /src
# fetch works for a branch, tag or commit hash alike
RUN git init . \
 && git remote add origin "${HAMH_REPO}" \
 && git fetch --depth 1 origin "${HAMH_REF}" \
 && git checkout --detach FETCH_HEAD \
 && git rev-parse HEAD > /source-commit
RUN pnpm install --frozen-lockfile
RUN APP_VERSION="${PACKAGE_VERSION}" pnpm run build

# Stage 2: same runtime image as upstream's addon.Dockerfile, with the package
# and entrypoint taken from stage 1 instead of the build context.
FROM node:${NODE_VERSION}-alpine AS nodebuild

FROM ghcr.io/hassio-addons/base:18.2.1

RUN apk add --no-cache libstdc++ bash
COPY --from=nodebuild /usr/local/bin/node /usr/local/bin/
COPY --from=nodebuild /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN \
    ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm && \
    ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx && \
    ln -s ../lib/node_modules/corepack/dist/corepack.js /usr/local/bin/corepack
RUN corepack enable

ENV SUPERVISOR_TOKEN=""
VOLUME /config

COPY --from=build /src/apps/home-assistant-matter-hub/addon.docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

ARG PACKAGE_VERSION="fork"
ENV APP_VERSION="${PACKAGE_VERSION}"
LABEL \
  io.hass.version="$PACKAGE_VERSION" \
  io.hass.type="addon" \
  io.hass.arch="aarch64|amd64"

RUN mkdir /install
COPY --from=build /src/apps/home-assistant-matter-hub/package.tgz /install/package.tgz
COPY --from=build /source-commit /source-commit
# Wrapper project so the tarball's "overrides" apply (same as upstream).
RUN printf '%s\n' \
      '{' \
      '  "name": "hamh-wrapper",' \
      '  "version": "0.0.0",' \
      '  "private": true,' \
      '  "dependencies": {' \
      '    "home-assistant-matter-hub": "file:/install/package.tgz"' \
      '  },' \
      '  "overrides": {' \
      '    "minimatch": "9.0.7",' \
      '    "path-to-regexp": "^8.4.0",' \
      '    "glob": "^13.0.0"' \
      '  }' \
      '}' > /install/package.json \
 && cd /install \
 && npm install --omit=dev --no-audit --no-fund \
 && ln -s /install/node_modules/.bin/home-assistant-matter-hub /usr/local/bin/home-assistant-matter-hub \
 && rm /install/package.tgz

CMD ["/docker-entrypoint.sh"]
