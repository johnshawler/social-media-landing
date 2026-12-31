# Handoff: rename "Band Essentials" to "Band Adventures" on the /band landing page, add "Band Adventures" to the header logo, rename the hero button, and replace the page's videos and game images

This folder holds everything needed to make the change:

| File | What it is |
|---|---|
| `README.md` | This note. |
| `band.html` | The full page with the changes applied. |
| `band.patch` | The same changes as a unified diff, for reference. |
| `media/` | 10 new files the page now uses: 2 silent videos, 2 posters, 6 game images (section 9). Upload these **before** deploying the HTML, or the page will show broken videos and images. |

Nothing has been deployed. The live page is unchanged.

Facts marked **Verified** were checked directly. Facts marked **Inferred** are best guesses from the outside, because we have no access to the trainer server, admin or source code. Please confirm the inferred points before relying on them.

---

## 1. Target page

- **Page to change:** https://trainer.thetamusic.com/band
- **Same page at other URLs (Verified):** `/band`, `/en/band` and `/en/social-media-landing` returned byte-identical HTML (33,521 bytes).
- **Same page from one source (Inferred):** these are probably aliases of one page or template, so a single source change should update all three. Check after deploying that each URL shows the new text.

## 2. Snapshot and provenance

`band.html` was built from a public snapshot of the live page.

**How the snapshot was taken (Verified):**
- **When:** 2026-12-31, about 15:33 UTC.
- **How:** ordinary HTTPS GET requests, with no login and no admin or server access.
- **Stable:** a repeat fetch returned the same bytes.
- **No per-visitor data:** the HTML contains no form tokens or session data.

**Snapshot details (Verified):**
- **Size:** 33,521 bytes.
- **Snapshot SHA-256:** `b9e28fee3008496e3a378ecbe37b9e4d4dadb61c9cd91147f3b32090a95e6d32`
- **Response headers:** `Server: Apache`, `Content-language: en`, `X-Commerce-Core: 3`, `Expires: Sun, 19 Nov 1978 05:00:00 GMT`, `Cache-Control: must-revalidate, no-cache, private`.

**`band.html` is that snapshot plus only the edits in section 3 (Verified):**
- **Size:** 33,975 bytes.
- **SHA-256:** `8d5535402236a9c961ea8cd93a12efb0b54d09df92480247e2b99390e9227eb2`

**`band.patch` (Verified):**
- **What it is:** the diff from the snapshot to `band.html`.
- **SHA-256:** `86881bc10f98611ed29d3f854af991bb9d4485ad453b9144e5fb44b0f25d2d80`

If the live page has changed since 2026-12-31, use section 3 to find each edit by its text, not by line number.

## 3. Exactly what changed (Verified)

There are five groups of edits. The line numbers refer to `band.html`.

### 3a. Header logo: "Band Adventures" stacked under "Theta Music"

In the header logo, the plain text `Theta Music` (snapshot line 236) is now two stacked lines (line 240):

```html
      <span class="logo-text"><span class="logo-name">Theta Music</span><span class="logo-sub">Band Adventures</span></span>
```

Four CSS rules were added to the page's existing `<style>` block. Lines 85–87 go right after the existing `.logo-mark` rule:

```css
.logo-text{display:flex;flex-direction:column;justify-content:space-between;height:30px;white-space:nowrap}
.logo-name{display:block;font-size:1.05rem;line-height:15px}
.logo-sub{display:block;font-size:.78rem;line-height:12px;opacity:.85}
```

Line 94 goes right after the existing `@media (max-width:420px)` header rule:

```css
@media (max-width:360px){.hdr .wrap{gap:12px}}
```

**How the sizing works:**
- **Height:** the two-line stack is exactly 30px tall, the same as the 30×30px logo mark (`.logo-mark`).
- **Alignment:** the 15px + 12px line heights, spread to the top and bottom edges, put the visible letters within about half a pixel of the mark's drawn top and bottom.
- **No wrapping:** `white-space:nowrap` stops "Band Adventures" wrapping on narrow phones. Without it, the line wrapped at 320px wide and the stack grew taller than the mark.
- **Narrow screens:** the 360px rule narrows the header gap from 24px to 12px on very narrow screens only, so the logo and the "See pricing" button still fit on one row.

The font is the logo's existing `Fredoka` (`--head`), at weight 600 and white. "Band Adventures" is smaller and at 85% opacity.

The logo link's existing `aria-label="Theta Music Trainer home"` was left unchanged. Screen readers announce that label instead of the visible text, so they will not read "Band Adventures" here. Change the label too if that matters.

### 3b. Deleted: the small orange line at the top

**Deleted:** the small line above the hero headline, near the top of the page. In the snapshot it was line 254:

```html
      <span class="eyebrow" style="color:var(--gold)">Band Essentials for beginning band</span>
```

It shows as small uppercase "BAND ESSENTIALS FOR BEGINNING BAND", gold/orange (`--gold`, #f2b233). The whole element is removed, so the `<h1>` is now the first item in `.hero-copy` (line 258). The other five eyebrow labels further down the page are untouched.

### 3c. Replaced "Band Essentials" with "Band Adventures"

| # | Line | Where | New text |
|---|---|---|---|
| 1 | 6 | `<title>` | `Band Adventures – Theta Music Trainer` |
| 2 | 273 | hero `<video id="heroVideo">`, `aria-label` | `Preview of Band Adventures games: …` |
| 3 | 315 | "Why directors switch" `<h2>` | `You teach it in class. Band Adventures makes it stick at home.` |
| 4 | 316 | the paragraph under that heading | `… Band Adventures turns that practice into short games …` |
| 5 | 363 | dashboard screenshot `<img>`, `alt` | `Teacher dashboard showing each student's completion, accuracy, points and color-coded progress by unit`. The course name was removed rather than renamed, because the screenshot itself still shows "Band Essentials 1" (section 9). |
| 6 | 393 | testimonial `<blockquote>` (see section 8) | `Theta Music Band Adventures allows me to spend more time doing what I love: teaching!` |
| 7 | 410 | FAQ answer to "How do students sign in?" | `Band Adventures integrates with Clever and ClassLink, …` |

### 3d. Hero button text

The second hero button (line 262) now reads **See the games** instead of "Watch the games". Its link is unchanged (`href="#games"`, which scrolls to the games section), as are its classes (`btn btn-ghost`). In the snapshot it was line 259:

```html
        <a class="btn btn-ghost" href="#games">See the games</a>
```

### 3e. New videos, posters and game images

Every media reference except the dashboard screenshot now points at a new file. The new files all use new names, so nothing already on the server is overwritten. That matters because the old game images may be used on other trainer pages.

| Line | Element | Old file | New file |
|---|---|---|---|
| 11 | hero poster `<link rel="preload">` | `sky-isles-poster.jpg` | `band-adventures-hero-poster.jpg` |
| 273 | hero `<video>` `poster` | `sky-isles-poster.jpg` | `band-adventures-hero-poster.jpg` |
| 274 | hero `<source>` | `sky-isles.mp4` | `band-adventures-hero.mp4` |
| 337 | games trailer `<video>` `poster` | `fantasy-poster.jpg` | `band-adventures-games-poster.jpg` |
| 338 | games trailer `<source>` | `fantasy.mp4` | `band-adventures-games.mp4` |
| 344 | game card 1 `<img>` | `files/images/fyb_course_read_rhythms_flute.png` | `band-adventures-read-rhythms.jpg` |
| 345 | game card 2 `<img>` | `files/images/fyb_course_finger_notes.png` | `band-adventures-fingering-trainer.jpg` |
| 346 | game card 3 `<img>` | `files/images/fyb_course_write_notes_flute.png` | `band-adventures-write-notes.jpg` |
| 347 | game card 4 `<img>` | `files/images/fyb_course_read_notes_flute.png` | `band-adventures-read-notes.jpg` |
| 348 | game card 5 `<img>` | `files/images/fyo_course_terms_and_symbols.png` | `band-adventures-terms-and-symbols.jpg` |
| 349 | game card 6 `<img>` | `files/images/fyo_course_read_key_signatures.png` | `band-adventures-key-signatures.jpg` |

All new paths in `band.html` are `/sites/kichijoji.thetamusic.com/modules/tmcustom/media/<new file>`, the folder the page's existing videos are served from. The six game images previously came from `/sites/kichijoji.thetamusic.com/files/images/`. If you would rather upload them somewhere else, change those six `src` paths to match.

The two video `aria-label`s were updated to list what the new videos actually show:
- line 273: `Preview of Band Adventures games: Read Rhythms, Fingering Trainer, Write Notes, Read Notes, and Terms & Symbols`
- line 337: `Trailer showing Read Rhythms, Fingering Trainer, Write Notes, Read Notes, Terms & Symbols and Key Signatures games`

The images' `alt` text, captions, card titles and all video attributes (`autoplay muted loop playsinline preload`) are unchanged.

After these edits, the page contains no other occurrence of "Band Essentials", in any capitalization.

## 4. What did NOT change (Verified)

The two files were compared mechanically.

- **Attributes:** every `href`, `src`, `poster`, `id`, `class`, `data-*`, `for`, `name`, `content` and `style` attribute is unchanged, with these exceptions:
  - the `class` and `style` of the deleted line
  - the three new `class` attributes on the logo's new `<span>`s (`logo-text`, `logo-name`, `logo-sub`)
  - the 11 media `href`/`poster`/`src` values listed in section 3e
- **Existing CSS:** no existing rule was edited or removed. Four rules were added (section 3a).
- **Scripts:** every `<script>` block is byte-for-byte identical.
- **Tracking:** the IDs are untouched:
  - TikTok Pixel: `DBOJMRRC77U4J2JR4IEG`
  - GA4: `G-VBTBC8EC0Q`
  - Google Ads: `AW-994651251`
  - Google Tag Manager: `GTM-MNH3SB3F`
- **Links:** every link and its target is unchanged, including `/en/social-media-pricing`, `/en/user/login` and the footer links.
- **Comments and other media:** all HTML comments are unchanged, including the existing commented-out "6 games" `float-badge`. The dashboard screenshot `progress-dashboard.png` (line 363) and every icon/logo path are unchanged.
- **Lowercase URLs and slugs:** none were renamed. One example is `/en/course/band-essentials-1`, which this page doesn't link to but the pricing page does.

## 5. How to use each file. Read this before editing

> **Do not blindly replace the page's source with `band.html`.**

`band.html` is the page as the browser receives it, after the server has rendered it. The source the server renders from is probably not plain HTML:

- **Twig in the source (Verified that the site owner's snippet has it):** the analytics/tag snippet the site owner supplied for this page contains Twig. It uses `{% set GA_MEASUREMENT_ID_… %}`, an `{% if "trainer.thetamusic.com" in url("<front>")… %}` check that picks different IDs per domain, `{{ GTM_MEASUREMENT_ID }}` and `{# … #}` comments.
- **Twig resolved in `band.html` (Verified):** that block appears with the trainer IDs filled in and the Twig removed.
- **Risk of a wholesale replace (Inferred):** replacing the template with `band.html` would hard-code the trainer IDs. It would also drop the per-domain switching and any other Twig, includes or variables in the source.

**Recommended approach:**
1. Open the real source of `/band`, whichever template, node body or block it is.
2. Upload the 10 files in `media/` (section 9), then make the edits in section 3 by hand: the logo markup and four CSS rules (3a), the deletion (3b), the seven replacements (3c), the button text (3d) and the media paths (3e). Find each one by searching for its old text or a nearby existing line, for example the `.logo-mark` CSS rule. `band.patch` shows the exact before and after of each line.
3. Treat `band.patch` as a guide to those line edits. It is a diff against the rendered snapshot, so it will probably not apply cleanly to a Twig template with `patch`/`git apply`, because line numbers and whitespace will differ.
4. Use `band.html` only as a visual and reference copy of the finished page. It is safe as a wholesale replacement only if the source turns out to be this exact static HTML, with no Twig or other server-side logic.

## 6. Source and deployment: what we know and don't know

**Verified:**
- **Server:** the page is served by Apache.
- **Media paths:** they live under `/sites/kichijoji.thetamusic.com/modules/tmcustom/media/`.

**Inferred:**
- **Drupal:** the site is probably Drupal, from the `Expires: 1978` header (Drupal's default) and `X-Commerce-Core` (Drupal Commerce).
- **Location of the source:** the media path suggests the page lives in a custom Drupal module named `tmcustom`, perhaps as a Twig template. It could instead be a node, block or theme template.

**Not known:** where the source is kept, how changes reach the server, and which caches sit in front of the page.

After deploying, a Drupal cache rebuild (for example `drush cr`) may be needed before the change shows. This is a suggestion, not something we confirmed.

## 7. Local verification and its limits

**What was checked (Verified):**
- **Same edits in both copies:** the same edits were applied to the site owner's GitHub Pages copy of this landing page. The edits in that copy and in `band.html` are identical; they differ only in line numbers and media paths.
- **Rendered in a browser:** the GitHub copy was served from a local web server and loaded in a Chromium-based browser. At desktop width:
  - the tab title read "Band Adventures – Theta Music Trainer"
  - the hero starts with the headline, and the small line is gone
  - the hero's second button reads "See the games" and still links to `#games` (checked in the source of both copies)
  - no visible text, `alt`, `aria-label` or `title` contains "Band Essentials"
  - all 24 links are present, 12 of them to pricing
  - the hero video autoplays
  - the TikTok Pixel and Google Tag Manager objects load
  - there are no console errors

- **Header logo layout:** measured in the browser at 1280×800 (desktop), 375×812 (phone) and 320×640 (small phone). At all three widths:
  - the "Theta Music" / "Band Adventures" stack is exactly 30px tall, the same as the logo mark
  - each line stays on one row (15px and 12px tall)
  - nothing overlaps
  - the page doesn't scroll sideways

  On desktop the visible letters line up within about 0.1px of the mark's drawn top and 0.5px of its drawn bottom. On phones the logo and "See pricing" share the header row, with no overlap. The header stayed 68px tall where it was measured, at 1280px and 375px.

- **New media, second round (2026-12-31):** the GitHub copy, with the new media, was rendered in headless Google Chrome from local files, with every outside host blocked except Google Fonts, so no tracking pixels fired.
  - At 1280px wide, both videos played and all six new game images showed.
  - At a true 375px and 320px viewport (the page inside an iframe of that width), the page is exactly as wide as the viewport, and no element sticks out past the right edge. The heading, buttons and cards fit.
  - Every new media path in the page resolves to one of the 10 files.
  - Both MP4s are H.264, 1280×720, 30 fps, with **no audio track**, and their index is at the front of the file, so they can start playing before they finish downloading.

**Limits. Not checked:**
- **`band.html` itself was not rendered.** Its relative paths (`/sites/…`, `/en/…`) only work on the trainer domain.
- **Not tested inside Drupal**, with the real template, theme or caching.
- **Only one browser engine, emulated phones:** no testing in Safari or Firefox, or on real phones or tablets. The phone widths above were emulated. Apart from the header logo, only the top of the page was checked visually.
- **Videos on real devices:** autoplay and looping were not tested on iOS Safari or Android.
- **Console errors were not re-checked** in the second round. Icons and logos hosted on the trainer domain showed as broken in that render only because outside hosts were blocked.
- **Font loading:** the logo sizing assumes the `Fredoka` web font loads, as it did in testing. If it fails, a fallback font may make the lines slightly wider or narrower.
- **The FAQ answer was checked in the source only**, since it sits inside a closed `<details>`.
- **Tracking was only checked for loading:** whether the tags send events correctly to TikTok and Google was not verified.

**Please check after deploying:** `/band`, `/en/band` and `/en/social-media-landing` on desktop and mobile, and Tag Manager / Tag Assistant if tracking matters.

## 8. Edited testimonial: please confirm

Line 393 is a quote attributed on the page to John Shawler, Band Director, Winfield Middle School. It was changed:

- **Before:** "Theta Music Band Essentials allows me to spend more time doing what I love: teaching!"
- **After:** "Theta Music Band Adventures allows me to spend more time doing what I love: teaching!"

This changes the wording of a quotation. It was changed because the request was to rename the product everywhere it shows. If the quote must stay verbatim, revert just this line.

## 9. Videos and images: what replaced what, and what still shows the old name

### Inventory of every video the page references (Verified)

The page uses exactly two `<video>` elements. Both now point at new files:

| Video | Old file (no longer referenced) | New file | Length | Sound |
|---|---|---|---|---|
| Hero (`#heroVideo`) | `sky-isles.mp4`, 33 s | `band-adventures-hero.mp4`, 2,977,272 bytes | 31.3 s | **Silent: no audio track** |
| Games trailer (`#gamesVideo`, "See it in action") | `fantasy.mp4`, 26 s | `band-adventures-games.mp4`, 1,768,741 bytes | 27.7 s | **Silent: no audio track** |

The old files are not deleted and are still on the server. With these edits the landing page no longer uses them. Both old videos showed the old name: a "Band Essentials" sign or banner at the start, and an end card reading "Theta Music Band Essentials … bandessentials.com". The old hero was also in a clay-style art look that the current platform doesn't show through its normal controls. The old `fantasy-poster.jpg` showed a "Band Essentials" banner.

### Where the new footage comes from (Verified)

- **Platform:** Music Adventures at https://trainer.thetamusic.com/adventures/. Version "v54" shows in the corner of every game frame.
- **Theme:** the platform's current visual theme, the one reached through its normal visible controls (Map, Chapter and Instrument menus). Footage comes from three chapter settings of that one theme: the forest islands of Chapter 1, the sky towers of Chapter 7, "The Twin Towers", and the volcanic Chapter 11, "The Dragon's Roost". No other theme or skin is shown, and the videos make no such claim.
- **How it was captured:** played with the game's normal on-screen controls. The site owner recorded it on 2026-12-31 with the macOS Screenshot tool's "Record Selected Portion" and "Capture Selected Portion", selecting only the game's playable area, with no browser chrome or menus.
- **Shown as captured:** no game pixels were repainted. The mouse pointer is visible in some scenes. The game's own score readout ("Correct 100%" and so on) shows the real session score.
- **Edits made:**
  - trimmed clips
  - brief freeze-frames to lengthen the very short clips
  - crossfades
  - a 4–6 px trim of the selection border
  - scaling to 1280×720
  - caption pills over a dark band that covers the game's own instruction bar
  - an end card: Theta logo, "Theta Music Band Adventures", "try it free at", **trainer.thetamusic.com/band**
- **Captions and fonts:** the captions reuse the old videos' wording. They are set in Arial Rounded Bold, not the page's Fredoka, because they were rendered offline.

**Hero video, in order:**
1. Chapter 7 title screen ("Music Adventures / Band 1 · Chapter 7: The Twin Towers"), Begin, and the camera flight. A "Theta Music Trainer · Band Adventures" pill and the caption "Fun games that turn practice into a daily habit" sit at the top.
2. The Chapter 11 title and flight.
3. Read Rhythms, flute: the taps, then all notes green.
4. Fingering Trainer, flute, E♭5: keys pressed.
5. Write Notes, F5: drag and quill, "Correct!".
6. Read Notes: D struck.
7. Terms & Symbols: "Quarter note" chosen.
8. End card.

**Games trailer, in order:**
1. Chapter 11 Read Rhythms: Listen playback with count-in.
2. Fingering Trainer, Write Notes, Read Notes and Terms & Symbols, as in the hero.
3. Chapter 7 Key Signatures: the question, then "Yes, all 7 notes!". The game's session score in the corner reads 80%, then 83%, because an earlier answer was missed.
4. End card.

**Posters:** `band-adventures-hero-poster.jpg` and `band-adventures-games-poster.jpg` are frames taken from 0.4 s into each new video, at 1280×720.

### The six game card images (Verified)

These are 1120×700 JPEGs at the cards' 16:10 shape, cropped to leave out the game's score and progress panel. The crop removes only the panel, not game text or controls.

| Card | File | Source and what it shows |
|---|---|---|
| 1 Read Rhythms | `band-adventures-read-rhythms.jpg` | Screenshot, 11:23:50. Correct result: all notes green, "Count in" sign intact. |
| 2 Fingering Trainer | `band-adventures-fingering-trainer.jpg` | Screenshot, 11:24:01. Clarinet, F4, before answering. |
| 3 Write Notes | `band-adventures-write-notes.jpg` | Last frame of the Write Notes recording: F5 written, correct. The mouse pointer is visible, as captured, below the book. |
| 4 Read Notes | `band-adventures-read-notes.jpg` | Screenshot, 11:24:23. E / F / G question, before answering. |
| 5 Terms & Symbols | `band-adventures-terms-and-symbols.jpg` | Screenshot, 11:24:33. Question, before answering. |
| 6 Key Signatures | `band-adventures-key-signatures.jpg` | Frame 0.5 s into the Key Signatures recording: the question with two flats, before answering. |

### Still showing the old name (not replaced)

| Asset | Line | Old name visible |
|---|---|---|
| `progress-dashboard.png` | 363, Progress Tracking section | The teacher dashboard screenshot still shows a "Band Essentials 1" course heading. It is still referenced and the image was not changed. Its `alt` text is now neutral ("Teacher dashboard showing each student's completion, accuracy, points and color-coded progress by unit"), so it no longer names a course the picture doesn't show. |

**Why it was not replaced (checked 2026-12-31):**
- **No current dashboard image on hand (Verified):** none was found among the site owner's recent local files.
- **Sign-in needed (Verified):** the teacher dashboard is behind a sign-in. Opening `https://trainer.thetamusic.com/en/user` without an existing session showed only the login form, so a current screenshot needs someone with a teacher account to sign in and take it. No sign-in was attempted.
- **The course may still be named "Band Essentials 1" (Inferred):** the public course page `/en/course/band-essentials-1` is still titled "Band Essentials 1" (section 10). A fresh dashboard screenshot may therefore show the same name until the course itself is renamed on the platform.

**To finish the rename:** rename the course on the platform, then replace `progress-dashboard.png` with a new screenshot of a demo class, not real students' data. Use a new filename and update line 363.

That is the only media on the page still showing the old name. The old videos, posters and game images listed above are no longer referenced.

## 10. Separate page left unchanged: pricing

The landing page's pricing buttons go to https://trainer.thetamusic.com/en/social-media-pricing.

That page is **out of scope and was not changed**. As of the 2026-12-31 snapshot (Verified), it still says "Band Essentials" in eight places:
- the `<title>` ("Theta Music Plans – Band Essentials")
- the meta description
- the logo's `aria-label` ("Back to Band Essentials")
- "every unit of Band Essentials"
- "All 12 Band Essentials units"
- "Assign Band Essentials to your students"
- "The complete Band Essentials 1 course: …"
- the "Band Essentials 1" heading

Its "try the course free" link goes to `/en/course/band-essentials-1`, a course page also titled "Band Essentials 1".

Visitors who click through from the renamed landing page will therefore still see the old name, until those pages are handled separately.
