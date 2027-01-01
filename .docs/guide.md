# Portfolio site — project guide

Jermaine Dennis's engineering portfolio. Started as a redesign of a bare-template
Wix site (`jermainedennis.wixsite.com/software-engineering`); rebuilt as a
standalone, hand-coded static site so it's real, free-hosted, and fully editable.

- **Live:** https://jdshaolinstar.github.io/engineering-portfolio/
- **Repo:** https://github.com/jdshaolinstar/engineering-portfolio (public)
- **Local dev:** `python -m http.server 8642` from this `site/` directory, then
  open `http://localhost:8642/index.html`. No build step — plain HTML/CSS/JS.

## Structure

```
site/
  index.html          all page content/markup
  styles.css           design tokens + all styling
  script.js             lightbox, nav toggle, scroll reveal, hero parallax
  pilot.js               opt-in "fly the page" easter egg (see below)
  assets/
    *.png/*.jpg           real project screenshots pulled from the old Wix site
    video/                 Yakimo and hackathon recordings, 720p copies (about 110 MB in all)
    posters/               one 960x540 poster per video, same file name; share.jpg = link preview
    resumes/
      jermaine-dennis-ai-engineer.pdf   PRIMARY — linked from nav + contact
      jermaine-dennis-fullstack.pdf     unlisted — direct-link only, for
                                          generalist-SWE outreach
```

Deploy = push to `main`. GitHub Pages serves the repo root directly, no CI/build.

## December 31, 2026 update: Yakimo, hackathons, SuperJay2

- **Yakimo** is now the full-width first project (`.flagship`): one lead video, six short ones, and
  what was engineered. The old cartoon-style video and the separate Event Matcher card are gone.
- **Hackathons** (`#hackathons`): the reel, six big entries, six small rows. Facts come from the
  `cheat-sheet.md` files in `marketing/library/7-hackathons/`. Say **12 builds in 46 days**
  (Nov 3 to Dec 18), ten solo. **Always credit:** Elfworld was built with Miguel Tillis Jr.,
  Dress Rehearsal with Thom. Numbers from simulations are described as simulated.
- **Videos are hosted here**, not linked from yakimo.co, so they can't break when that site
  changes. New one: 1280 wide, H.264 CRF 26, faststart, poster 960x540, keep it under 25 MB.
- **SuperJay2** (the owner's own Yakimo agent) walks on the page: the loader script at the end of
  `index.html`. Its settings are on Yakimo under Websites, "Engineering portfolio"; it only
  works on `jdshaolinstar.github.io`. It knows the facts in the Yakimo repo's
  `docs/marketing/about-jermaine.md`. Any link with `data-ask-agent` opens its chat, and falls
  back to yakimo.co/superjay2.
- **Résumé**: `jermaine-dennis-ai-engineer.pdf` is the December 2026 two-page version. Sources:
  `Documents/resumes/Jermaine Dennis AI Engineer Resume 12 2026` (.docx and .pdf).

## Hand-coded projects switch (December 31, 2026)

Jermaine's request: people may wonder if he can code or only vibe codes, so the older projects say so.

- A project counts as **hand-coded** if it was built before 2025. Jermaine's cutoff is when serious
  everyday users started vibe coding (early 2025). The ChatGPT copy-and-paste years before it count
  as hand-coded, because they still took real engineering skill. One later exception, on his word:
  WebXR AI Whiteboard (2025), labeled "80–90% hand-coded". Nine in all. The other eight: QSeeme 2019, D2Chill 2021, Hululuup, Hololoop Shops
  and Foodsnapz 2023, Resume Sensei, Podz and Video Matting 2024. Years come from the demo videos'
  upload dates, and from commits for Hululuup (Dec 2022) and Video Matting (Aug 2024).
- Say "before vibe coding" or "before AI coding agents", never "before AI" or "no AI help": ChatGPT
  already existed for the 2023-24 ones.
- The page top and the résumé are written for recruiters: job titles first, then named companies and
  checkable results. Keep both saying the same facts (seven years of engineering, 2nd place, retailers).
- Everything else has `data-era="agents"` and is hidden by the switch (`.is-hand-coded` on `<html>`,
  set in `script.js`), including the whole hackathon section. A new project gets that attribute.
  If the number of hand-coded projects changes, change "Nine" and "Eight" in the
  note, and the résumé's "Videos of all nine".
- `#hand-coded` in the address opens the page with the switch on. The résumé links to it.

## Design system

- **Palette:** near-black ink (`--ink #0b0d10`) + warm paper text (`--paper
  #ecebe4`) + a depth-sensor-inspired cyan/amber duotone (`--cyan #4de1ee`,
  `--amber #f2a65a`) — chosen because the subject's real work is spatial/depth
  video (2.5D conversion, point clouds), not a generic AI-portfolio accent.
- **Type:** Space Grotesk (display/headings), IBM Plex Sans (body), IBM Plex
  Mono (tags, eyebrows, nav labels, captions).
- **Signature element:** hero has a CSS perspective grid floor + scattered
  point-cloud dots that parallax on mouse move — nods to the depth-mapping /
  spatial-video theme.

## Content notes (why things are the way they are)

- Content is pulled from the **real** old Wix site: 14 projects, 20 real video
  assets (2 native Wix clips, 16 YouTube, 2 Vimeo) plus 3 real screenshots.
  Nothing is placeholder/invented — verify against the live Wix site or resumes
  before adding new project copy.
- Videos load lazily in a full lightbox modal (`#lightbox` in index.html,
  logic in `script.js`) — not inline in the small card, since that was
  reported as unusable ("thumbnails too small").
- **Résumé:** two versions exist. `ai-engineer.pdf` is the public default
  (linked from nav/footer/contact) per Jermaine's explicit choice — it matches
  the site's "XR & AI Software Engineer" framing. `fullstack.pdf` is kept
  unlisted for when he wants to send the broader generalist pitch directly.
- **About section** — real bio arc, corrected once already: BFA Illustration
  (University of the Arts, Philadelphia) → Gnomon + early Hollywood work (LA)
  → nine years in Tokyo (VR/CG/anime projects), of which two and a half years
  specifically were at Square Enix (Final Fantasy, Kingdom Hearts, did the
  FFVII Remake key art) → Thor: Love and Thunder lighting at Method Studios →
  pulled into software full time. Don't compress "nine years in Tokyo" back
  down to "at Square Enix" — that was the original mistake.
- Explicitly **left out**: GDC 2026 Event Finder traction numbers (800+ views,
  10+ conversations, 97/100 QR-scan conversion) — Jermaine's call, felt the
  scale could read as small to some viewers. Don't re-add without asking.
- Social links: the old Wix site had dead placeholder icons (`facebook.com/wix`
  etc., never customized). Real links now: LinkedIn
  (`linkedin.com/in/jermaine-dennis-813212a/`) in nav + footer, and the two
  live Yakimo products linked directly from the Yakimo AI Agents card:
  `yakimo.co/superjay2` (Jermaine's own agent) and `yakimo.co/remi` (photoreal agent).
- Style rule from Jermaine: avoid em dashes in body copy (reads as AI-written).
  Watch for this in future edits — grep for `—` before finishing a copy pass.

## Pilot mode (`pilot.js`)

**Auto-starts on desktop** (`min-width: 900px`, `pointer: fine`, `hover: hover`
— same check gates the toggle button's visibility). This was a deliberate
scope change from the original "opt-in only" design (see git history) — made
explicitly at Jermaine's request after he'd tried the opt-in version and
wanted it as the default entry experience. Still fully skipped under
`prefers-reduced-motion` (module no-ops entirely if set), and never disables
normal scrolling/clicking — everything still works with the mouse/scroll
wheel exactly as if pilot mode didn't exist.

- Keys typed in a text field, shortcuts such as Ctrl+S, and Enter on a focused link are left alone
  (`belongsToPage`). SuperJay2's chat is in a shadow root, so check `composedPath()[0]`, not `e.target`.
- Toggle button bottom-left (SuperJay2 starts in the bottom-right corner): "🚀 Fly the page" / "🛬 Land" → click to
  manually stop or relaunch (auto-start only fires once, at page load).
- **W A S D** — fly a small canvas-drawn ship around; A/D and W/S apply
  spring/friction physics (`ACCEL`/`FRICTION`/`MAX_SPEED` constants). Ship
  rotates to face its direction of travel (`atan2` + smoothed turn).
- Holding **W/S** also calls `window.scrollBy({ top, behavior: 'instant' })`
  to drive the page. **Important:** must stay `behavior: 'instant'` — the site
  has `scroll-behavior: smooth` globally on `<html>` for anchor nav links, and
  a plain `scrollBy(0, n)` inherits that, causing competing eased-scroll calls
  every animation frame (this was a real bug: made flight feel ~20x slower
  than intended). If `SCROLL_SPEED` ever needs retuning again, remember the
  perceived speed is now the *true* speed — no hidden damping.
- Flying over any `.media` element (video/image card) or `.project__link`
  (the "Try SuperJay" / "See Remi" / 3D Cloud links) adds `.is-buzzed`, drawn
  as a cyan glow via CSS.
- **Space / Enter**: if a target is currently buzzed (direct overlap), clicks
  it immediately (opens the lightbox, or follows the link). Otherwise fires a
  small glowing orb from the ship's nose in its current facing direction —
  the orb travels each frame and checks point-containment against every
  `.media`/`.project__link` rect; on any hit it clicks that target and clears
  **all** in-flight orbs (so a volley can't double-open something, e.g. spawn
  two new tabs off the same link). Orbs expire after `ORB_MAX_AGE` frames or
  once off-screen.
- **Esc** or clicking the toggle again exits cleanly: removes listeners,
  clears `.is-buzzed`, hides canvas, restores button label/state.
- **Hint text** is three explicit lines (`<br>` in the markup, not
  width-dependent wrapping): controls, what Space does (spelled out - it
  either opens what you're on or fires at something in range - don't
  compress this back into a vague "open/fire"), and a reassurance that mouse
  and scrolling still work normally (important since pilot mode auto-starts;
  non-gamers shouldn't feel like control was taken away from them). It fades
  by itself: `HINT_DISMISS_MS` (6s) after the ship appears, or as soon as the
  reader scrolls more than `HINT_SCROLL_PX`, whichever comes first (changed
  Dec 31, 2026: it used to wait for 10s of held W/A/S/D, so for anyone who
  only scrolled it covered headings for the whole visit). Time is counted
  per frame, so a background tab doesn't use it up. `start()` resets
  `hintShownMs`, `hintScrollY` and `hintDismissed` every time (including
  manual relaunch via the toggle), so landing and flying again always shows
  the hint fresh - don't let that regress to "once per page load" again.
  It hides with `visibility`, not `display`, or the fade doesn't play.
- Ship handling speed: `ACCEL`/`MAX_SPEED` were halved once already (0.7->0.35,
  9->4.5) per feedback that default felt too fast to control precisely.
- **Asteroids**: small jagged rocks (`makeAsteroid()`) scattered across the
  *entire* document height, not just the hero - deliberate choice, since
  pilot mode already flies the whole page, confining them to the hero would
  leave the other ~95% of the flight empty by comparison. Density is one per
  `ASTEROID_SPACING` (217px of scroll height) - tripled from an initial
  ~650px pass per feedback. Orbs destroy them on contact (small debris burst
  via the shared `particles` array); unlike hitting a video/link, destroying
  an asteroid only consumes that one orb, not the whole volley, since there's
  no double-open risk. Every `ASTEROID_RESPAWN_MS` (10s) of real time,
  `topUpAsteroids()` refills back to the original target count
  (`asteroidMax`) if any were destroyed, so a long flight doesn't permanently
  deplete the field. Regenerated fresh every `start()` call (same as the hint
  timer), using `document.documentElement.scrollHeight` read at that moment.
  **Real bug already hit and fixed here:** the header is `position: sticky`
  (always pinned at the top of the viewport regardless of scroll position),
  so any asteroid whose scroll-adjusted screen Y fell within the header's
  band rendered on top of the nav. Both the draw loop and the orb-collision
  loop skip asteroids with `screenY < HEADER_HEIGHT` for this reason - don't
  replace that with a plain off-screen-margin check (e.g. `< -60`), which is
  what caused the bug the first time.
- Pauses (ship freezes, no scroll) while the video lightbox is open
  (`body.lightbox-open` check), so it doesn't fight with video playback.
- `SCROLL_SPEED` has been tuned twice already based on real hands-on feedback
  (not synthetic testing — synthetic `dispatchEvent` key-hold tests in an
  unfocused/automated browser window are unreliable for this, since
  `requestAnimationFrame` gets throttled without real OS focus; trust a human
  actually pressing keys over automated timing measurements). Current value:
  `9`. If it still feels off, that's the constant to adjust — round-trip with
  Jermaine testing on localhost before committing.
- **Watch out for this class of bug again:** don't build a "does this match
  X.is-buzzed OR Y.is-buzzed" check as a template string over a comma
  selector, e.g. `` `${'.media, .project__link'}.is-buzzed` ``. That produces
  `.media, .project__link.is-buzzed` — `.is-buzzed` only binds to the last
  clause, so `.media` alone (unconditional) matches instantly. This exact bug
  shipped once already (`activateBuzzed()`/`clearBuzzed()` used
  `` `${TARGET_SELECTOR}.is-buzzed` ``, so Space always "hit" the first video
  on the page regardless of ship position). Fix was a separate
  `BUZZED_SELECTOR` constant with `.is-buzzed` written explicitly on each
  clause. If adding more target types later, extend `BUZZED_SELECTOR`
  the same explicit way — don't reintroduce the templated-comma-selector
  shortcut.

## Known-good workflow for changes

1. Edit files directly (no build step).
2. Serve locally (`python -m http.server 8642` from `site/`) so changes are
   visible immediately at `localhost:8642` — no restart needed per edit.
3. `git add -A && git commit -m "..." && git push` from `site/` — pushes
   straight to `main`, GitHub Pages redeploys automatically in under a minute.
4. Git identity is already configured (`jdshaolinstar` /
   `jermainedennis@live.com`), remote `origin` already points at the GitHub
   repo — no auth setup needed.

## Open items / ideas not yet done

- Pilot-mode speed/feel may still need another tuning pass.
- No custom domain set up (currently on the free `github.io` subdomain) —
  purely optional, only if Jermaine wants one later.
- Sax/flute/jazz piano aside was added to About per Jermaine's request as a
  small personal touch — low priority either way, already resolved.
