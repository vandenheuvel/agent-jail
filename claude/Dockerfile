# syntax=docker/dockerfile:1.9
#
# claude-jail: the workstation (../Dockerfile, agent-jail) with Claude Code on
# top, started through claude-start, which runs it with
# --dangerously-skip-permissions and sets its defaults (Remote Control on).
#
# BASE is the workstation image, which the Makefile builds first and passes in.
# The build context is this directory, so nothing outside it -- the workstation,
# Codex next door -- reaches this image except through BASE.
ARG BASE=agent-jail:latest
FROM ${BASE}
# BASE ends at the FROM and is not declared again: buildah puts every ARG in
# scope into each RUN's cache key, and the base's name is no part of what is
# built on it. So a renamed base, or a test build under another IMAGE_PREFIX,
# still finds the agent's install in the cache.
ARG TARGETARCH

# The base sets this too, and it comes along under podman's --format docker;
# said again so that every RUN here has -e and pipefail whatever the format.
SHELL ["/bin/bash", "-eo", "pipefail", "-c"]

# The base hands on its user, claude; the install is root's.
USER root

# ---- Claude Code ------------------------------------------------------------
# ADD of the registry's `latest` metadata makes the published version this
# layer's cache key, so a rebuild picks up a new release instead of silently
# serving a stale one -- and the Makefile's start-up check, which builds the
# base and then this, is a cache hit all the way until Claude Code publishes.
# Then this install and the few small layers after it rebuild: one npm
# install, and nothing of the base. Codex's image does the same with Codex's
# metadata, and a release of either touches only its own image.
#
# The install then makes the npm prefix writable for the container user with a
# find rather than `chmod -R`, and that one choice is most of what an update
# costs. chmod calls fchmodat on every file it visits, whether the mode changes
# or not, and on the overlay filesystem a build runs on that copies the file up
# into the layer being built. Over /opt/npm-global -- promptfoo alone is 2.6 GB
# -- it made each agent's layer a 3.7 GB copy of the whole npm tree, written and
# committed for every release. The find is a+rwX spelled as a test, a missing
# rw bit or a directory or executable missing an x bit, so it touches only what
# npm just unpacked and the layer is the size of the agent.
#
# --allow-scripts names the one package whose postinstall this image genuinely
# depends on: it replaces bin/claude.exe with the native binary for the
# platform. npm 11.19 still runs unreviewed install scripts and only warns
# about them, but the warning is the announcement of a stricter default, and
# under that default the skip is silent -- the build would succeed and ship a
# placeholder stub instead of `claude`. Naming the package also keeps the
# warning out of every start-up update check. `claude --version` then proves
# the native binary actually landed, so the failure is a failed build rather
# than a broken image. It runs as root with HOME still claude's, so whatever it
# writes there is handed back to the owner of HOME.
ADD https://registry.npmjs.org/@anthropic-ai/claude-code/latest /tmp/cc-latest.json
RUN --mount=type=cache,target=/opt/npm-cache,sharing=locked,id=npm-${TARGETARCH} \
    npm install -g --allow-scripts=@anthropic-ai/claude-code @anthropic-ai/claude-code \
 && claude --version \
 && find /opt/npm-global ! -type l \
      \( ! -perm -0666 -o \( -type d -o -perm /0111 \) ! -perm -0111 \) \
      -exec chmod a+rwX {} + \
 && rm /tmp/cc-latest.json \
 && chown -R --reference="$HOME" "$HOME"

# ---- no self-updates --------------------------------------------------------
# Claude Code updates itself, and in here the update has nowhere to go. Its
# background updater runs `npm install -g` over the copy above, which the
# writable /opt/npm-global lets it do, and the new version lands in the
# container's own layer, which --rm throws away when the session ends; until
# then the session that downloaded it is still running the old binary. What
# moves it is the Makefile's start-up check, which rebuilds the layer above.
#
# DISABLE_AUTOUPDATER stops the updater and leaves `claude update` working by
# hand; DISABLE_UPDATES would refuse that too, telling you to ask your
# administrator. It also stops plugin auto-updates, unless
# FORCE_AUTOUPDATE_PLUGINS says otherwise -- and plugins live in ~/.claude in
# the home volume, where an update does persist and nothing else refreshes
# them, so those stay on.
#
# This and everything after it come after the install, so that editing any of
# it rebuilds what follows and leaves Claude Code where it is.
ENV DISABLE_AUTOUPDATER=1 \
    FORCE_AUTOUPDATE_PLUGINS=1

# ---- no telemetry -----------------------------------------------------------
# Claude Code sends usage analytics and error reports to Anthropic, asks now
# and then how a session went, and fetches feature flags, which are what its
# A/B experiments run on. These turn all four off. DISABLE_TELEMETRY stops the
# analytics and the flag fetch together -- Claude Code fetches flags only while
# analytics are on, so the two cannot be had apart. With flags off, a feature
# Anthropic rolls out by flag stays at the default built into the release, and
# a session here cannot take over one started remotely.
#
# Remote Control (/remote-control, /rc) is one of those features, but with
# telemetry off Claude Code grants it on the sign-in's plan instead: a
# claude.ai Pro, Max, Team or Enterprise login gets it with no flag fetched.
# CLAUDE_CODE_DISABLE_FEATURE_FLAGS takes that away, so it is not set: while
# DISABLE_TELEMETRY holds it adds nothing, since the fetch is already off. It is
# the switch to bring back should a release ever fetch flags with telemetry off.
# With both set, the error /rc prints names DISABLE_TELEMETRY all the same.
#
# CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC would cover all of this in one
# switch, but it also refuses to publish Artifacts, use Projects, upload files,
# download plugin archives, run the built-in gh api or use Remote Control, so it
# stays unset.
ENV DISABLE_TELEMETRY=1 \
    DISABLE_ERROR_REPORTING=1 \
    CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1

# ---- permission prompts -----------------------------------------------------
# --dangerously-skip-permissions leaves a few checks standing -- rm on a target
# that cannot be resolved before it runs is one -- and a session stops at those
# and asks anyway. claude-permission-hook answers them as a PermissionRequest
# hook, which is the one thing that can. It goes in the managed-settings drop-in
# directory, where nothing in the home volume or a project overrides it, like
# the flag itself. It runs only when a dialog is about to come up, which under
# the flag is seldom, so it costs a session nothing otherwise.
RUN --mount=type=bind,source=claude-permission-hook,target=/tmp/claude-permission-hook \
    install -m 0755 /tmp/claude-permission-hook /usr/local/bin/claude-permission-hook \
 && install -d /etc/claude-code/managed-settings.d \
 && echo '{"hooks":{"PermissionRequest":[{"hooks":[{"type":"command","command":"/usr/local/bin/claude-permission-hook"}]}]}}' \
      > /etc/claude-code/managed-settings.d/claude-jail.json

# ---- claude.ai connectors and skills ----------------------------------------
# A claude.ai login brings that account's connectors and skills into every
# session, and in here most of them only take up context. The connectors --
# Gmail, Drive, Calendar, Slack, Notion, Figma and some fifteen more on the
# account this was written against -- each put their tools and instructions
# into the session, and one not signed in puts an authenticate tool there
# instead. disableClaudeAiConnectors stops Claude Code fetching them at all.
# It is all of them or none: Claude Docs goes with the rest, and
# `"deniedMcpServers": [{"serverName": "claude.ai Gmail"}]`, by the name /mcp
# shows, is the way to drop some and keep others.
#
# The account's skills are synced into ~/.claude/skills/synced, and each one's
# description is in every session's skill listing. Most stay: docx, pdf, xlsx
# and pptx are files a session here may well be handed. skillOverrides takes
# out two that have no use in a container: google-workspace, which works on
# Google files through the connectors switched off above, and morning, a daily
# brief. "off" hides a skill from Claude and from / autocomplete both, and
# applies to synced skills by bare name. syncClaudeAiSkills: false would stop
# the sync and drop all of them.
#
# Managed settings, like the permission hook, so that nothing in the home volume
# or a project brings them back: it takes a rebuild to change these. A file of
# its own, which Claude Code merges with the hook's.
RUN echo '{"disableClaudeAiConnectors":true,"skillOverrides":{"google-workspace":"off","morning":"off"}}' \
      > /etc/claude-code/managed-settings.d/claude-ai.json

# ---- entrypoint -------------------------------------------------------------
# box-init, from the base, and then claude-start, which writes the image's
# defaults for Claude Code into the user settings in the home volume, each only
# while it is unset there, and execs claude --dangerously-skip-permissions. The
# defaults: Remote Control in every session, and the bypass-permissions warning
# taken as accepted.
RUN --mount=type=bind,source=claude-start,target=/tmp/claude-start \
    install -m 0755 /tmp/claude-start /usr/local/bin/

# The base by its own name rather than ${BASE}: podman keys a LABEL step on
# its text before expansion, so the value would be whichever name built these
# layers first -- and an image under another IMAGE_PREFIX is these same layers.
LABEL org.opencontainers.image.title="claude-jail" \
      org.opencontainers.image.base.name="agent-jail"

USER claude
ENTRYPOINT ["box-init", "claude-start"]
