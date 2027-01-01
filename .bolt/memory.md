# Project memory

## Product intent & audience

- Project is "Monic" — a personal finance app design showcase presenting ~22 mockup screens rendered inside phone frames (design showcase, not a functional app).
- Audience: viewers/reviewers evaluating the UI design; polish and visual consistency of the mockup gallery matter more than app logic.

## Brand personality & voice

- Clean, modern fintech aesthetic (not further specified by the user).

## Visual design & UX direction

- Mockup screens organized in balanced phone-frame layouts; structural symmetry across the gallery is a quality bar.
- Icons come from Lucide; only icons present in the `iconMap` (86 in use) are bundled. Avoid deep-package import paths — import from the package's main entry; known pitfall: renamed icons like `check-circle-2` and exports without the `Icon` suffix.
- Paired elements must stay consistent: income/expense cards on the dashboard share the same color-overlay treatment.
- Quick-action buttons (Budget, Transfer, Adjust balance, etc.): two-word labels centered, not touching card edges.
- Filter buttons in the Transactions screen should avoid unnecessary template wrappers so they don't shrink on narrow frames.
- Version labels must stay consistent across page header, description, and settings screen (currently 2.1).

## Decisions, constraints & rationale

- Project migrated from a single static `index.html` to a Vite structure: `index.html`, `src/main.js` (all display logic), `src/styles.css` (Tailwind theme), `vite.config.js`, and `dev`/`build` scripts in `package.json`.
- Tailwind and Lucide now load from local packages, not CDNs — the preview no longer depends on internet sources.
- Fixed a Vite error-overlay failure caused by importing icons via deep paths inside the Lucide package; consolidated into a single main-entry import of only used icons. Bundle JS dropped from ~562 KB to ~76 KB.
- Earlier fixes: mislaid `div`s in Transfer and Account detail screens; removed an unknown icon in Notifications.
- All 22 screens verified rendering; production build passes.

## Open questions & assumptions

- Assumed "rapikan" meant fixing visual/markup inconsistencies rather than redesigning; no explicit design system or brand guide exists yet.
- Version "2.1" chosen as canonical — user has not confirmed.
- No stated requirements yet for responsiveness, accessibility, or whether mockups will become a working app.
- Motivation for the Vite migration (beyond fixing the preview) not stated; CDN-to-local dependency shift assumed acceptable.