# PostGIS 3.6 + h3 on Postgres 18, for amd64 and arm64.
# The official postgis/postgis image is amd64-only. Used by integration tests now and
# self-hosted deployments later. The base image already carries the PGDG apt repository.
# Pinned by digest (the multi-arch index), so a rebuild gets the same base; Dependabot proposes updates.
FROM postgres:19.0-bookworm@sha256:f8b826440669ad283328d2ac8326682539eddd91867904ad5abf4ec19269d241

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        postgresql-18-postgis-3 \
        postgresql-18-postgis-3-scripts \
        postgresql-18-h3; \
    rm -rf /var/lib/apt/lists/*
