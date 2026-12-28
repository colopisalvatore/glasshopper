# Changelog

All notable changes to this project are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning follows [SemVer](https://semver.org/).

## [Unreleased]

### Docs (0.4.7)
- README "Multi-dashboard" section and status table rewritten for the hub model: dashboards are created from the Glasshopper Manager panel (not one config entry per panel from the integrations screen), legacy entries migrate automatically. Flagged by @frenck when approving the HACS submission. Marked "HACS default repository" done — glasshopper was merged into the HACS default list on 2026-12-28.

### Fixed (0.4.6)
- `StandaloneDashboardView` no longer runs file I/O on the event loop: path resolution, the traversal check and the `is_file` lookups move into a single executor helper (`_resolve_target`), run via `async_add_executor_job`. Previously every dashboard page and asset request did these synchronously, stalling the whole Home Assistant loop on slow storage. Reported by @frenck during HACS review.
- `_install_from_bytes` calls `registry.ensure_root()` (a `mkdir`) inside the executor job instead of on the event loop, so template installs (service, WebSocket and upload) no longer block the loop.

### Security (0.4.5)
- The `install_template`, `reload_templates` and `remove_template` services now require an **administrator**, matching the admin gate already enforced on the equivalent WebSocket commands (`glasshopper/templates/*`) and the upload endpoint. Previously any logged-in Home Assistant user — not just admins — could install a template from an arbitrary URL or delete a dashboard directory. Reported by @frenck during HACS review.

### Changed (0.4.5)
- `hacs.json` now requires Home Assistant **2026.3.0+** — the version from which HA serves a custom integration's in-repo brand icons via the brands proxy. Below that the integration shipped no icon with nothing to explain why.
- The README architecture section is rewritten to match what 0.4.x actually installs (Manager admin panel, template registry, per-dashboard `public` flag, admin-gated management), and the stale blanket "Zero auth" claim is dropped.

### Added (0.4.4)
- **Grid** renders and controls `cover`, `lock` and `media_player` tiles: blind position with open/stop/close plus a travel slider, explicit lock/unlock buttons, and media transport. The setup wizard already offered these domains, but the board had no renderer for them and showed a bare, uncontrollable state.
- `glasshopper.zip` is attached to every version release, so the integration can be installed by hand without HACS ([manual install](https://docs.glasshopper.dev/guide/install-hacs#manual-install-no-hacs)).
- One-click **My Home Assistant** links: adding the HACS custom repository with the category pre-filled, and starting the integration setup.

### Fixed (0.4.4)
- Grid tiles show the entity's Home Assistant friendly name again; the board was overriding it with a humanized entity id.
- Grid's header count includes open covers and playing media, not only entities in the `on` state.

### Added (0.3.0) — Manager panel
- A single admin **Glasshopper Manager** sidebar panel (a bundled React app) to create/edit/delete dashboards and install/manage templates visually — no more "Add integration" per dashboard.
- Install templates three ways: a built-in **catalog** (free templates 1-click; premium link to the store), **from URL**, and **file upload** (`.zip`).
- WebSocket API (`glasshopper/dashboards/*`, `glasshopper/templates/*`, `glasshopper/catalog/*`, admin-only) and an HTTP upload endpoint (`/api/glasshopper/upload`).
- Dashboards now live in a single Store (`.storage/glasshopper.dashboards`) owned by one hub config entry.

### Changed (0.3.0)
- **Data model:** one-config-entry-per-dashboard is replaced by a single hub entry + Store list. Existing dashboards are **auto-migrated** on upgrade (their panels and `/custom-dashboard/<slug>` URLs keep working); the per-dashboard config/options flow is removed.

### Added
- HA custom integration `glasshopper`: multi-dashboard ConfigFlow + OptionsFlow, an install-a-template-from-URL step in the Add Integration wizard (no YAML needed), services (`install_template`, `reload_templates`, `remove_template`), and a standalone `/custom-dashboard/<slug>/` view.
- A bundled `minimal` template seeded into `<config>/glasshopper_templates/` on setup, so a fresh install always has a working template (no chicken-and-egg dead end).
- Five React hooks: `useEntity`, `useService`, `useHistory`, `useArea`, `useTheme`.
- Same-origin bridge to `window.parent.hassConnection` for zero-auth panel mode; standalone dev mode with a long-lived token.
- `create-glasshopper` CLI scaffold and a VitePress documentation site.
- Three free dashboard templates (Aria, Grid, Pulse) plus the template registry and its JSON schema.

### Changed
- Templates now build with a relative base (`VITE_BASE=./`) so assets resolve under `/glasshopper_files/<id>/` at any mount point.
- Build output moved from `custom_components/glasshopper/frontend/` to `custom_components/glasshopper/bundled/minimal/` (seeded at runtime), aligning the dev build with the registry the integration actually reads.
