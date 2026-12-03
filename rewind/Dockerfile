#syntax=docker/dockerfile:1
###############################################################################
# HAOS add-on wrapping the pre-compiled upstream Rewind image.
#
# Upstream: https://github.com/BernardoGiordano/rewind (GPL-3.0)
# Base image: bernardogiordano/rewind on Docker Hub: node:22-alpine with the
# built app in /app/dist. Since upstream 1.1.0 (Nov 2026) the author
# publishes bare semver tags alongside `latest`, so the image is pinned by
# release tag, the same convention as Maloja and Feishin.
#
# To move to a new Rewind release: bump REWIND_VERSION, update config.json's
# "version" upstream part, push. CI bumps the packaging suffix and publishes.
# Rollback: revert REWIND_VERSION to the previous tag and rebuild.
###############################################################################

ARG REWIND_VERSION=1.2.0
ARG RELEASE_NOTES_URL=https://github.com/BernardoGiordano/rewind/releases/tag/
FROM bernardogiordano/rewind:${REWIND_VERSION}

# jq is used by run.sh to read the Supervisor-provided add-on options.
# GPL-3.0 compliance: ship the license text alongside the app
# (same pattern as AudioMuse-AI).
RUN apk add --no-cache jq curl \
    && mkdir -p /usr/share/doc/rewind \
    && curl -fsSL -o /usr/share/doc/rewind/LICENSE \
       "https://raw.githubusercontent.com/BernardoGiordano/rewind/master/LICENSE" \
    && apk del curl

COPY run.sh /run.sh
RUN chmod +x /run.sh

# EXPOSE is documentation only — the Supervisor routes traffic via the
# `ports` mapping in config.json. Rewind always listens on 4000 inside the
# container (PORT env is set there).
EXPOSE 4000

# The base image has no ENTRYPOINT (its CMD runs node directly), so a plain
# CMD override is enough — no s6/PID-1 problem like Maloja. run.sh execs
# node, keeping PID semantics for clean SIGTERM shutdown.
CMD ["/run.sh"]
