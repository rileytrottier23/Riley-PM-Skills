# Changelog

Newest first.

- 2026-12-18 — Removed `mine/competitive-research-report` and `mine/stakeholder-deck-builder`: neither loaded once since usage logging began (2026-10-07). 13 skills total. (v1.4.0)

- 2026-12-14 — Re-synced vendored Dean Peters skills 476ae12 (v0.86) → 222e27f (v0.87). Only `roadmap-planning`
  changed: Now/Next/Later horizons are now confidence levels (above 80%, about 50%, below 30%) instead of quarters,
  and the example uses outcome headlines. It points to upstream's new `now-next-later-roadmap` skill, which is not
  vendored here. 15 skills total.

- 2026-11-30 — Weekly tidy: marketplace description no longer mentions the removed Gene Dai collection. 15 skills total.

- 2026-11-25 — Removed the `pm-skills-digidai` plugin and `vendored/digidai-product-manager-skills`: it overlapped `prd-spec-writer` and the Dean Peters pack and never loaded. 15 skills total. (v1.3.0)

- 2026-11-16 — Re-synced vendored Dean Peters skills a03af68 → 476ae12 (v0.86). Eight of the twelve changed:
  the advisor and workflow skills now open in a default "Guided" entry mode in the same turn instead of
  waiting for a mode pick, `ai-shaped-readiness-advisor` shows a Known / Assumed / Missing / Conflicting
  read of pasted context, and `pol-probe` fixes its cross-skill links. 16 skills total.

- 2026-10-19 — Removed `mine/fdd-writer` and `mine/deterministic-logic-spec` (moved to a private repo). 16 skills total.
- 2026-09-23 — Added `mine/fdd-writer`, Added `mine/deterministic-logic-spec`. 18 skills total.
- 2026-08-23 — Created from the split of Riley-Claude-Skills into three domain repos. Holds the
  product-management bucket: `mine/` (prd-spec-writer, stakeholder-deck-builder, competitive-research-report)
  and `vendored/` (Dean Peters ×12, Gene Dai ×1). 16 skills total.
