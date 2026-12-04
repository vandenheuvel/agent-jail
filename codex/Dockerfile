# syntax=docker/dockerfile:1.9
#
# codex-jail: the workstation (../Dockerfile, agent-jail) with Codex on top,
# and Codex as the entrypoint.
#
# Built the way ../claude/Dockerfile is, and the reasons written there hold
# here: BASE is the workstation, which the Makefile builds first and passes in;
# the build context is this directory; the registry's `latest` metadata is the
# install's cache key, so a Codex release rebuilds this image and nothing else;
# and the find makes the install writable without copying the npm tree.
ARG BASE=agent-jail:latest
FROM ${BASE}
# BASE is not declared again, as in ../claude/Dockerfile.
ARG TARGETARCH

SHELL ["/bin/bash", "-eo", "pipefail", "-c"]

# The base hands on its user, claude; the install is root's.
USER root

# ---- Codex ------------------------------------------------------------------
# Codex takes no --allow-scripts, unlike Claude Code, and that is a property of
# the package rather than an omission: @openai/codex has no install scripts at
# all. The native binary arrives as a per-platform optionalDependency --
# linux-x64 and linux-arm64 both exist, so this resolves on either architecture
# the image builds for -- and bin/codex.js execs whichever one npm resolved.
# The stricter npm default Claude Code's install is written against therefore
# cannot affect this one. `codex --version` still runs, for the same reason as
# there: it is what distinguishes a resolved platform binary from a wrapper
# with nothing behind it, and turns that into a failed build rather than a
# broken image.
#
# Nothing needs to be installed alongside it. Codex sandboxes the commands it
# runs -- Landlock and seccomp for read-only, bubblewrap for workspace-write --
# and the base's bubblewrap layer is the one it picks up, for the reasons given
# there. Both modes work inside the container under the run flags the Makefile
# passes, with no added capability and no loosened seccomp profile, and
# `codex sandbox` shows it without spending a token on the model:
#
#   codex sandbox -- touch x                     # read-only: denied
#   codex sandbox -c sandbox_mode=workspace-write -- touch x
ADD https://registry.npmjs.org/@openai/codex/latest /tmp/codex-latest.json
RUN --mount=type=cache,target=/opt/npm-cache,sharing=locked,id=npm-${TARGETARCH} \
    npm install -g @openai/codex \
 && codex --version \
 && find /opt/npm-global ! -type l \
      \( ! -perm -0666 -o \( -type d -o -perm /0111 \) ! -perm -0111 \) \
      -exec chmod a+rwX {} + \
 && rm /tmp/codex-latest.json \
 && chown -R --reference="$HOME" "$HOME"

# ---- no self-updates --------------------------------------------------------
# Codex checks the registry at start-up and offers to run that same install,
# and in here the update has nowhere to go: it would land in the container's
# own layer, which --rm throws away. What moves Codex is the Makefile's
# start-up check in front of `make codex`. The switch is a config key, set in
# the system layer of Codex's config, so a value in ~/.codex/config.toml still
# wins.
RUN install -d /etc/codex \
 && echo 'check_for_update_on_startup = false' > /etc/codex/config.toml

# The base by its own name, for the reason given in ../claude/Dockerfile.
LABEL org.opencontainers.image.title="codex-jail" \
      org.opencontainers.image.base.name="agent-jail"

USER claude
ENTRYPOINT ["box-init", "codex"]
