# Project memory

## Product intent & audience

- Project is "Monic" — a personal finance app design showcase. The deliverable is a static `index.html` presenting ~22 mockup screens rendered inside phone frames (a design showcase, not a functional app).
- Audience: viewers/reviewers evaluating the app's UI design; polish and visual consistency of the mockup gallery matter more than app logic.

## Brand personality & voice

- Clean, modern fintech aesthetic (not yet further specified by the user).

## Visual design & UX direction

- Mockup screens are organized in balanced phone-frame layouts; structural symmetry across the gallery is a quality bar.
- Icon usage relies on Lucide (loaded via CDN); icon names must exist in the loaded version or they render blank. Known pitfall: renamed icons like `check-circle-2`.
- Keep paired elements consistent: income/expense cards on the dashboard should share the same color-overlay treatment.
- Quick-action buttons (Budget, Transfer, Adjust balance, etc.): two-word labels should be centered and not touch card edges.
- Filter buttons in the Transactions screen should avoid unnecessary template wrappers so they don't shrink disproportionately on narrow frames.
- Version labels must stay consistent across page header, description, and the settings screen (currently unified as 2.1).

## Decisions, constraints & rationale

- No build tooling existed; `package.json` was missing (caused `npm install` errors). A minimal `package.json` was created to keep the terminal clean — the project itself is a single static HTML file.
- Fixed mislaid `div` elements in the Transfer screen and Account detail; removed an unknown icon in the Notifications screen.
- All rendered markup verified: balanced tags, no build errors, all 22 screens render.

## Open questions & assumptions

- Assumed "rapikan" meant fixing visual/markup inconsistencies rather than redesigning; no explicit design system or brand guide exists yet.
- Version "2.1" was chosen as the canonical version — user has not confirmed.
- No stated requirements yet for responsiveness, accessibility, or whether these mockups will become a working app.