# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

# Container Apps runs linux/amd64 only, and the dev host here is arm64 (Docker
# Desktop on Apple Silicon). A native build produces an image that crash-loops
# with an exec format error and no other clue, so every build for deployment
# must pass --platform linux/amd64. The Makefile's `build` target does it rather
# than leaving it to memory.

# Both stages come from jay-withers/dev-containers, which holds what every
# Python app here used to repeat: the Python digest, Debian security updates,
# pip's removal, the uid 10001 user, and uv for the builder. Keep the two at the
# same version — Renovate raises them together. python-app-builder is built FROM
# python-app, and that is load-bearing rather than tidy: the runtime stage
# copies the whole virtualenv, and a venv is bound to the exact minor version
# that created it. See jay-withers/gym-log's Dockerfile for the outage that
# taught this.
FROM ghcr.io/jay-withers/dev-containers/python-app-builder:v0.25.102@sha256:4883b9c4d9ae6240c2f88d774ba1ce9573bc3b4aa43b035eeabdfa87ffba070e AS builder

# python-app already sets this; restated because the relative COPYs below
# depend on it, and hadolint cannot see a WORKDIR set by the parent image.
WORKDIR /app

# Dependencies before source, so editing a module does not re-resolve the
# whole environment. --frozen fails rather than silently updating uv.lock,
# which is what makes the image reproducible.
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-install-project --no-dev --no-editable

COPY src ./src
# --no-editable matters: without it uv installs the project as a link back to
# /app/src, and the runtime stage copies only the virtualenv — leaving a .pth
# that points at a directory which does not exist there. The failure is a bare
# "No module named 'marketagent'" from an image whose venv looks complete.
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-editable


# Brings /app/.venv/bin on PATH and WORKDIR /app.
FROM ghcr.io/jay-withers/dev-containers/python-app:v0.25.102@sha256:54113f11aaef94e3d2d741c13af83a98dda44192a0bc29b0d663fdc14b4cd639

# This label is what connects the pushed package to this repository, and the
# connection is what gives a workflow's GITHUB_TOKEN write access to it. Both
# packages were first pushed by hand without it, so they were user-scoped and
# unlinked, and cd-publish failed with `denied: permission_denied:
# write_package` however its `packages: write` permission was declared.
# It also replaces the label python-app inherits, which would otherwise link
# this image to dev-containers.
LABEL org.opencontainers.image.source="https://github.com/jay-withers/market-agent"

COPY --from=builder --chown=10001:10001 /app/.venv /app/.venv

# python-app already runs as this user; restated so this file alone says the
# image is non-root (repo-agent's container.runs_as_root reads only this file)
# and stays so if the base ever changes. Numeric, because a runtime enforcing
# runAsNonRoot has to resolve the user without reading /etc/passwd.
USER 10001

EXPOSE 8000

# The probe target. Kept in the image so `docker run` and Compose can use the
# same check Container Apps does.
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD ["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=3).status == 200 else 1)"]

# One image, five entrypoints: Terraform sets `command = ["marketagent"]` and
# picks the workload with `args`.
ENTRYPOINT ["marketagent"]
CMD ["api"]
