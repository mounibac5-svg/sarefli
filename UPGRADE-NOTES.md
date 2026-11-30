# Upgrade notes — SarefLi

## Implemented in this delivery

- Refreshed the visual system with a restrained 2.5D direction: layered gradient surfaces, soft depth shadows, interactive icon tiles, responsive cards, and lightweight motion.
- Improved mobile spacing, controls, navigation and responsive calculator grids.
- Added Arabic, English and French UI selection with RTL/LTR direction switching.
- Currency converter presents the foreign-currency amount and its DZD equivalent in separate result panels; buy/sell quotes are listed separately for each market with source and date labels.
- Rebuilt the budget entry flow around taps: income/expense toggle, icon-based category picker, amount presets tailored to the selected category, one-tap payment methods, and optional date/note fields.
- Added monthly income/expense totals, balance, positive or negative savings rate, full category breakdown, spending cap, current-month daily allowance, recent-transaction filters and CSV export. The transaction history shows the latest six records first, with an expand/collapse control.
- Added input validation for car-import estimates and initialized default duty/tax rates before first render.
- Removed an unverified placeholder contact email and replaced it with a clear pre-launch configuration notice.
- Added category-specific amount presets, made payment method selection visible by default, and kept date/note as optional advanced fields. Users can edit saved transactions in place or delete them.
- Updated mobile safe-area spacing and keyboard focus styles, plus reduced-motion support.
- Made the home-page cards open the selected calculator directly, and updated service-worker cache version to v4.
- Added CSV formula-injection protection for free-text notes.
- Budget entries, preferences and favorites remain local to the current browser/device.
- Added PWA manifest, application icons, service-worker caching and browser install prompt support.

## Important limitations

- Currency quotes are dated snapshots, not a live data provider. No live FX API or background update service has been configured in this delivery.
- Budget storage uses browser localStorage; clearing browser/site data may remove it.
- The PWA install/offline flow must be verified on the deployed HTTPS domain and on target devices.
- A full production build could not be run in this environment because dependency installation timed out. Run `npm install`, `npm run typecheck`, and `npm run build` locally before publishing.

## Validation in this delivery

- TypeScript/TSX syntax parsing: 21 files, zero syntax diagnostics.
- Focused `Budget.tsx` and `PercentCalculator.tsx` TypeScript checks using temporary React/Lucide declarations: passed. A whole-source TypeScript check with lightweight external-library stubs also passed; this is a source-level check, not a substitute for the final dependency-backed build.
- TypeScript/TSX parser: 21 source files, zero syntax diagnostics.
- CSS parser and `public/sw.js` JavaScript syntax check: passed.
- Corrected a missing fallback icon reference in the calculator hub.
- Full Vite production build: not completed because the npm dependency installation timed out in the working environment. Run the full install and build on the user's computer before publishing.
