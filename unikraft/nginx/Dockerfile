FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc AS prep

ARG BANGS_URL="https://raw.githubusercontent.com/imputnet/helium-services/refs/heads/main/svc/bangs/bangs.json"
ARG DICT_COMMIT="eb106bd524eea61487644fffeec0d229fa41791a"

RUN apk add --no-cache curl

RUN set -eux; \
    mkdir -p /srv/bangs /srv/dictionaries/dict; \
    curl -fsSL -o /srv/bangs/bangs.json "$BANGS_URL"; \
    gzip -k9 /srv/bangs/bangs.json; \
    curl -fsSL "https://chromium.googlesource.com/chromium/deps/hunspell_dictionaries/+archive/$DICT_COMMIT.tar.gz" \
        | tar xz -C /srv/dictionaries/dict; \
    find /srv/dictionaries/dict -type f -not -name '*.gz' -exec gzip -9 {} \;

FROM nginx:1.31-alpine3.24-slim@sha256:c293b28729906d97fa5302fce3bd79bd27a3ea9a5d9604e21c6ff0ebf14549fc

RUN apk add --no-cache ca-certificates

COPY --from=prep /srv /srv
COPY ./nginx.conf /etc/nginx/nginx.conf
