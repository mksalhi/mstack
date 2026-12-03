# Layout shift causes

Symptom → cause → fix. Every fix makes the final size known before the content arrives.

## Fonts

- Every page shifts a few px early, lines rebreak → web font swaps over a fallback with different metrics → a fallback `@font-face` with `size-adjust` and `ascent-/descent-/line-gap-override` generated from the real files (`next/font` does it; else `fontaine` or Capsize). Guessed values move the shift instead of removing it.
- Headings shift, body doesn't → display font loads late → `<link rel="preload" as="font" type="font/woff2" crossorigin>` for the one or two above-the-fold faces, plus a matched fallback.
- Any swap unacceptable → `font-display: optional` (first visit may keep the fallback).
- Bold or italic jumps separately → only regular preloaded → variable font, or preload the used weights.
- Icons pop in from letters or squares → icon font → inline SVG with `width` and `height`.

## Media and embeds

- Content jumps when an image loads → `<img>` without size → `width`/`height` attributes plus `height: auto; max-width: 100%`. For uploads and CMS, store dimensions at upload and render them.
- Avatar 0×0 then 32×32 → size the wrapper; the initials fallback takes the same box.
- `next/image` `fill` collapses → give the parent a size or `aspect-ratio`.
- Video or iframe pops from 300×150 → `aspect-ratio: 16 / 9; width: 100%`.
- Tweet, map or other embed grows in steps → wrapper `min-height` at the typical rendered height.
- Inline SVG huge, then shrinks → `width` and `height` attributes on every inline SVG.
- Carousel height changes per slide → fix to the tallest slide or `aspect-ratio` on the track.

## Async data and skeletons

- A block appears between sections after load ("3 pending invites", upsell) → reserve its space, move it where it pushes nothing, or render it on the server.
- Spinner, then a tall list → skeleton at the content's size.
- Filter, sort or page collapses the list → keep previous data while refetching (`placeholderData: keepPreviousData`, SWR `keepPreviousData`) with a quiet pending indicator.
- `<Suspense fallback={null}>`, `React.lazy` or `dynamic()` pops in → fallback at the content's size; don't lazy-load above the fold.
- Table columns reflow → `table-layout: fixed` with explicit widths.
- Header count ("Members (12)") appears late → reserve its width.
- Skeleton rows a few px short → text bars sit in a box of the full `line-height`, not `font-size`.
- Skeleton count, padding or optional lines differ from the real item → render the real component in a loading state (`<Row loading />`); count from the page size.

## Text and numbers

Tabular figures on changing numbers: [typography](../typography/index.md).

- 9 → 10, "9m" → "10m" pushes neighbors → `min-width` in `ch` for the realistic maximum, or place it where growth pushes nothing.
- Button resizes on label change (Save → Saving…, Copy → Copied!) → stack every label in one grid cell, hide inactive ones with `visibility: hidden`:
```css
.labels { display: inline-grid; }
.labels > * { grid-area: 1 / 1; }
.labels > [data-hidden] { visibility: hidden; }
```
- Spinner replaces the label → keep the label with `visibility: hidden`, spinner over it.
- Text shifts when bold on hover or selection, or a variable weight animates → reserve the bold width:
```css
.tab::after { content: attr(data-text); font-weight: 600; visibility: hidden; display: block; height: 0; overflow: hidden; }
```

## Interaction states

- Card or tab nudges 1–2px on hover, focus or select → transparent border in every state, colored when active; or `box-shadow`/`outline`.
- Error pushes submit down → reserve one line under each input, or a summary above the form.
- "Saved" pushes the button → reserve its space, or tooltip or toast.
- Toast pushes content → toasts are always fixed overlays.
- Content moves a second after a click → show the pending state at the final size immediately, then fill it.

## Overlays and scrollbars

Test with scrollbars always visible (macOS: Appearance → Show scroll bars → Always); overlay scrollbars hide this class from you, not from Windows users.

- Page shifts ~15px left when data arrives, or right when a dialog opens → `scrollbar-gutter: stable` on `html` (or `padding-right` compensation that fixed headers also get).
- Cookie, announcement or "new version" bar pushes the page → render it on the server, or make it a fixed overlay.
- Ad slot resizes → `min-height` for the most common size; never collapse an empty slot after load.
- Chat widget or consent manager pushes content → fixed overlay.

## Viewport

- On a scrolling page, full-height sections resize mid-scroll → `dvh` tracks the toolbar; use `svh` for section heights. `dvh` stays right for fixed shells and overlays per [mobile-web](../mobile-web.md).
- Sideways shift by the scrollbar width → `width: 100%`, not `100vw`.

## Server rendering and hydration

- "Sign in" swaps to an avatar → read the session on the server, or a placeholder at the signed-in size.
- Sidebar opens then collapses → store the state in a cookie, not `localStorage`.
- Theme-dependent layout swaps → blocking inline `<head>` script sets `data-theme` before paint.
- Mobile layout then desktop → CSS media queries for layout; JS `useMediaQuery` only for behavior.
- `if (!mounted) return null` → render the server-safe version at the same size.
- Dates or numbers change length → same locale and time zone on server and client, or a fixed-width placeholder.
- Unstyled flash, then reflow → critical CSS in `<head>`; server-side extraction for CSS-in-JS.

## Scroll position

- Reading position moves as content loads above → don't insert above the reader; show a "3 new posts" pill. `overflow-anchor` isn't in every browser (check Safari).
- Prepending older chat messages jumps → add the `scrollHeight` difference to `scrollTop`.
- `#section` lands wrong → reserve space above, `scroll-margin-top` for sticky headers.
- Back restores the wrong position → restore after data is ready, or cache the list.

## Animation

- Neighbors move during an animation → animate `transform`/`opacity` ([animate](../animate/index.md)); an accordion moving its neighbors is expected.
- Sticky header changes height when stuck → keep its in-flow height constant; scale contents with `transform`.
