# Standalone video app

This repository owns its frontend, design system and deployment configuration.
VHNESS owns the shared engine and `@subcult/archive-viewer` package. Import the
published package; never copy or edit shared implementation here. The legacy combined-engine package dependency, pnpm lock, engine digest and
release receipt change together through that reviewed lane. The public headless
API uses the separate `deploy/archive-core.env` and `deploy/core-release.json`
API-only lane; its upgrades do not require frontend package or lockfile changes. The former generated viewer
manifest is retained in docs/legacy-viewer-manifest.json for migration provenance.
Existing generated deployment tools remain pinned by docs/engine-tools.json.

Run make verify. Browser rendering, decoding, audiovisual review, shared-channel
timing, independent restore and deployment are separate checks. Runtime data,
media and secrets stay outside Git. Public deployment requires its separate
owner decision. Preserve original dates, source credit and replay labels.

Keep the independence notice and the removal contact. Link to subcult.tv, never to
Patreon or the support page: this site serves episodes other people own. The
Internet Archive donation link is fine, because none of that money goes to SUBCULT.
