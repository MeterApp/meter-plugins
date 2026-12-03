# Changelog

## 2.0.10 (2026-12-03)

- Released with Meter Rides. This plugin did not change.

## 2.0.9 (2026-12-03)

- The plugin's title is now MeterApp for Drivers & Fleets. Tools, skills and sign-in did not change.

## 2.0.8 (2026-12-02)

- The AI phone booking agent's tools and this README say the agent answers calls to the fleet's number only and always opens by saying it is an AI. Driver productivity now lists drivers by name and no longer orders them by revenue. Skills and sign-in did not change.

## 2.0.7 (2026-12-02)

- `references/data-model.md` now names each object a tool returns and points to `explain_data` and https://www.meterapp.co/llms-full.txt for its fields, which keeps the plugin within the directory's size limit. Tools, skills and sign-in did not change.

## 2.0.6 (2026-12-02)

- Split the generated references into smaller files so the directory's policy review can read all of them, and list the author as meterapp.co. Tools, skills and sign-in did not change.

## 2.0.5 (2026-11-11)

Configure personal booking policies, driver websites and notification preferences. Manage booking blocks and pauses on personal and fleet calendars, update existing fleet webhooks, and remove unused service zones.

## 2.0.4 (2026-11-10)

Fleet admins can connect an existing custom domain, check its DNS status, or disconnect it after confirmation. Settings guidance now covers service boundaries, fares and websites, and explains how to enable changes.

## 2.0.3 — 2026-11-08

- Reworded the skills and references for the directory's automatic check. Tools, skills and sign-in did not change.

## 2.0.2 — 2026-11-08

- The README and this changelog are shorter, and now match Meter Rides: the README covers only the plugin, and this file starts at 2.0.0. Tools, skills and sign-in did not change.

## 2.0.1 — 2026-11-08

- The plugin ships only file types the Claude plugin directory accepts from organizations that are not Verified: the SVG logo is gone, and Codex and the directory listing use a PNG logo instead. Tools, skills and sign-in did not change. The README no longer lists the separate command-line package.

## 2.0.0 — 2026-11-05

Before 2.0.0 this marketplace offered one plugin, `meter`, connected to both Meter servers. The Anthropic Directory pairs a plugin with one connector, so there are now two plugins, one per server: `meter-fleet` (Meter for Drivers & Fleets) and `meter-rides` (Meter Rides). Sign-in, tools and what you can do have not changed.

If you installed `meter@meterapp-meter`, uninstall it and install one or both of the new plugins. Claude Code:

```text
/plugin uninstall meter@meterapp-meter
/plugin marketplace update meterapp-meter
/plugin install meter-fleet@meterapp-meter
/plugin install meter-rides@meterapp-meter
```

Codex:

```bash
codex plugin remove meter@meterapp-meter
codex plugin marketplace upgrade meterapp-meter
codex plugin add meter-fleet@meterapp-meter
codex plugin add meter-rides@meterapp-meter
```

This plugin is `meter-fleet`: it connects only to `https://www.meterapp.co/api/mcp/fleet`, and its references list only that server's tools. The `meter-ride` skill and the rider parts of `meter-driver-personal` moved to `meter-rides`.

Earlier releases are the `v1.5.3` tag and older in this repository.
