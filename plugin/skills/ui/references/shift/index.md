# Layout shift

Find content that moves when the user didn't move it, fix the cause, prove it on video. Long data: [break](../break/index.md). Motion that feels wrong: [animate](../animate/index.md).

## Rules

- Slow, cold, two widths. Slow 4G or slower, cache off, 390px and 1440px. A pass on a fast machine with a warm cache proves nothing.
- Fix the cause: make the final size known before the content arrives (reserved space, explicit dimensions, matched font metrics, fixed-width numbers, a skeleton at the content's size). Never hide, fade or delay content to mask a shift, or add `min-height: 100vh` to a wrapper.
- Not just load. The shifts that cause mis-taps come later: an error pushing submit down, "Copied!" resizing its button, a banner above the row being clicked, 9 becoming 10.
- Expected movement isn't a shift: content moving because the user asked, as they ask (accordion, expand, add). A result landing a second after the click is a shift.
- The report names what moved; the cause is usually the thing above or beside it that changed size. Group by cause and fix it once in the shared component.
- The Layout Instability API misses transforms, cross-origin iframes, an element growing without moving anything, off-screen shifts, and text whose width changes in place. Watch the video, not just the numbers.
- Never handle credentials. The user signs in through `login`.

## Steps

1. Map every route and main flow (sign in, create, edit, search, filter, paginate, submit, dialogs, tabs). Note which need auth or seed data. Without a way in, have the user run `node shifts.cjs login shifts.config.cjs`; gitignore the saved session.
2. Measure. Copy [scripts/shifts.cjs](scripts/shifts.cjs) into the project (its header documents the config), `npm i -D playwright-core`, `npx playwright-core install ffmpeg`, start the app, then `node shifts.cjs run shifts.config.cjs before`. It throttles, records each shift with the elements that moved, outlines them red on video, and writes `out/layout-shift/before/report.md`. Without a browser, use the DevTools Layout Shifts track or reason from [CATALOG.md](CATALOG.md), and say which findings were measured and which inferred.
3. After interaction. Add every main flow as a config `flow`; shifts within 500ms of input are `afterInput`, judge each. Then check by hand: form errors, buttons whose label changes, ticking counters, prices and relative times, hover on links and tabs, opening dialogs and menus (scrollbar), the end of infinite lists, toasts and late banners.
4. Diagnose each shift against [CATALOG.md](CATALOG.md).
5. Fix at the source, in the project's idiom.
6. Prove: `node shifts.cjs run shifts.config.cjs after`, then `node shifts.cjs compare before after` for side-by-side videos in `out/layout-shift/compare/`. A red outline on the right means the fix didn't land.

## Output

| # | Severity | Where | What moved | Cause | Fix (`file:line`) | Before / after |
|---|---|---|---|---|---|---|

Severity: Mis-tap (an interactive element moves while tappable), Jump (visible content moves with no user cause), Jitter (small or repeated: text width on a number update, 1px border on hover). Worst first. Then one line per fix on its trade-off, then shifts whose cause is outside the code (third-party embeds, ads, unpredictable backends) with what reduces each. Close with before/after CLS per page.

Variants: `<route or component>` scopes the run; `audit only` stops after step 4; `fix all` / `fix 1, 3` applies named fixes, then step 6.
