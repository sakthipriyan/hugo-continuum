# Changelog

All notable changes to this theme are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the theme adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Sites pin this theme by version, so an entry here is what a consumer reads when
deciding whether to bump. Layouts, partials, config keys and template behaviour
belong here; CI and tooling do not — they change nothing a consuming site
receives.

Entries begin at the next release. For `v0.17.0` and earlier the commit history
is the record.

## [Unreleased]

## [0.29.2] - 2026-12-20

### Fixed

- Slidetake 0.7.2: an inline logo (`logo_position: inline`) is the same size
  on screen as the corner logo, on every slide and at any window size, so it
  no longer changes size between inline and `<!-- logo: corner -->` slides.

## [0.29.1] - 2026-12-20

### Fixed

- Slidetake 0.7.1: an inline logo (`logo_position: inline`) keeps one size on
  screen, the size it has on a full chart slide, instead of growing on short
  slides the camera zooms in on.

## [0.29.0] - 2026-12-20

### Added

- Slidetake 0.7.0: a deck's logo can sit inside each card, top right in its
  header, with `logo_position: inline` in the front matter or
  `<!-- logo: inline -->` on a slide. The card keeps its full size, and
  `<!-- logo: url, corner -->` keeps a slide's logo in the corner.

## [0.28.3] - 2026-12-19

### Changed

- Slidetake 0.6.3: a table after `<!-- steps -->` reveals one row per press,
  its header shown from the start, instead of appearing whole in one press.

## [0.28.2] - 2026-12-14

### Fixed

- Slidetake 0.6.1: leaving a slide with the camera behind it for a slide with
  the camera in its corner, the card no longer ends up under the camera.
- Slidetake 0.6.2: recording in Chrome, the slides fill the screen once the tab
  is shared, without Chrome's grey at the sides or black strips above and below.

## [0.28.1] - 2026-12-06

### Added

- Slidetake decks show a mark at the head of the header trail, before the site
  name, as the site's own header does: the section's `logo`, else the site's
  `params.logo`. The logo is used as a mask over the link's colour, so it takes
  the header's ink in light and dark.

## [0.28.0] - 2026-12-05

### Added

- Header mark: `params.logo` puts an icon beside the site name on the site
  header, and a section's `logo` front matter replaces it on that section's
  header (falling back to `params.logo`). One mark per header. An SVG from the
  site's `static/` is inlined and drawn in `--on-accent`, so it follows the
  header's colour and the light/dark theme; other formats render as `<img>`.
  On a phone, a section header with a mark drops the site name and the bar,
  leaving the mark and the section name. Unset, the header stays text-only.
- A section's `logo` also marks its pill in the site header and replaces its
  emoji on its home-page card, drawn in the pill's ink and the section's ink.
- Section favicons: a section's `icons` and `appleTouchIcon` front matter,
  shaped like `params.icons` and `params.appleTouchIcon`, replace the site's
  on every page the section owns.

### Changed

- Slidetake 0.6.0: a deck's `logo:` can be a map, `light` and `dark` images
  that follow the theme and named `variants`; a slide picks one with
  `<!-- logo: name -->`, names an image of its own, or hides the logo with
  `<!-- logo: none -->`. A single image still works.

## [0.27.7] - 2026-11-15

### Changed

- Tools follow the section accent: unit and mode toggles, share and calculate
  buttons, result and input/output card borders, the timeline, and the plan and
  contribution table headers use `--accent-line`, `--accent-surface`,
  `--on-accent` and `--accent-ink` (each falling back to `--secondary-color`)
  instead of fixed blue, orange and green. Summary and asset table headers lose
  their highlight.
- Tool scripts load with `relURL` instead of `absURL`, so a tool works when the
  dev server is opened from another device.

## [0.27.6] - 2026-11-08

### Changed

- Slidetake 0.5.9: a chart that a step reveals (after `<!-- steps -->`) grows in
  as it appears, as a chart does when its slide opens.

## [0.27.5] - 2026-11-08

### Changed

- Slidetake 0.5.8: on a published page (no recording), a slide with the camera
  behind it shows as its card instead of words beside an empty camera frame.
  `hugo server` previews keep the frame, since recording works there.

## [0.27.4] - 2026-11-08

### Changed

- Slidetake 0.5.7: a picture beside the camera (`behind left` or `right`) fills
  its half at its own shape, so a phone screenshot runs most of the frame's
  height; a carousel's pictures keep one size, long captions included.

## [0.27.3] - 2026-11-08

### Fixed

- Slidetake 0.5.6: a take no longer loses about a quarter of a second as the
  camera's box starts to move (a split screen, the words swapping sides); a
  downloaded video keeps each frame's own time, so it no longer stutters where
  the recording was smooth; retaking a deck's first slide starts on that slide.

## [0.27.2] - 2026-11-07

### Fixed

- Slidetake 0.5.5: a chart grows in when its slide is reached going forward and
  shows already drawn going back, so a recording that steps back stays clean;
  moving between a split slide and a plain card cross-fades in place instead of
  flying across the map; a line chart's lines and points are their full size.

## [0.27.1] - 2026-11-07

### Fixed

- Slidetake 0.5.4: a bar or line chart's value labels read cleanly in dark mode
  (the text colour, no outline), and a chart on a `<!-- view: full -->` card
  fills the card. In a portrait deck a full card is 9:16 and fills the column.

## [0.27.0] - 2026-11-07

### Changed

- Slidetake 0.5.3. For readers: Keys and Fullscreen are icons beside
  light/dark, so the header stays on one line on narrow screens, and the Keys
  card no longer lists the editor (E), which decks on a site don't have. The
  first slide's title fades up instead of scrambling.
- Under `hugo server` (recording): the camera can sit behind the slide's words
  (`<!-- camera: behind -->`, `left`, `right`, `top`, `bottom`, `solid`,
  `clear`), a deck can be portrait (`format: portrait`, 9:16 for Shorts and
  Reels), and takes join without freezes.

## [0.26.0] - 2026-10-31

### Added

- Slidetake decks record again under `hugo server`: the author's local preview
  gets ● Studio, Camera and the bottom bar (Slidetake 0.4.2, with its
  `recording: true`), to record in the browser or with OBS where the deck is
  written. A built site stays a viewer for readers.

### Fixed

- Slidetake decks keep the section's colours even when a deck sets its own
  `accent:` (which now only applies on slidetake.com and `npx slidetake`).

## [0.25.0] - 2026-10-31

### Changed

- Slidetake 0.4.0. A Slidetake deck on the site is a viewer only: `?obs` no
  longer brings back the camera and recording controls. Record the deck's
  markdown on slidetake.com or with `npx slidetake`, where Slidetake Studio
  records in the browser or with OBS. Also: Graphviz diagrams in the section's
  colours for dark and light, code blocks that widen their card instead of
  scrolling, and image cards with consistent text.

### Fixed

- Slidetake decks: an image with text beside it is a split card again, and a
  square or tall image's caption stays inside its card.

## [0.24.1] - 2026-10-28

### Fixed

- Slidetake 0.3.4: in light mode, the Slidetake credit in a deck's header is
  visible on the section's coloured band (it was the band's own colour).

## [0.24.0] - 2026-10-28

### Changed

- Slidetake 0.3.3: ` ```svg ` drawings in a deck are drawn inline, so they can
  use the deck's colours (`currentColor`, `var(--text)`, `var(--accent)`) and
  switch with dark and light. Scripts, styles and links inside them are removed.

## [0.23.0] - 2026-10-28

### Changed

- Slidetake 0.3.2: `<!-- steps -->` reveals everything after it on the card
  until a `<!-- steps: off -->`; diagrams and charts get carousels like images;
  the header trail and active layout button stay readable on a header in the
  section's own colour.

### Fixed

- Slidetake decks: in dark mode, sub-headings use a lightened shade of the
  section accent instead of the raw accent, which sank into the card for a
  dark accent such as navy. A section can set `accentSoftDark` to choose it.

## [0.22.0] - 2026-10-28

### Changed

- Slidetake 0.3.1: its own colour is seafoam; full-screen cards are a 16:9
  frame placed like other slides; layouts are offered alphabetically with path
  as the default; live editing fixed; the keys card links to slidetake.com/docs.
  Sections that set `accentFrom` keep their own colours.

## [0.21.0] - 2026-10-27

### Added

- Slidetake decks wear their section's colours: the accent band behind the
  header and the accent ink in light mode, the dimmed wash and brighter ink in
  dark, from the section's `accentFrom`, `accentTo`, `accentInk`, `onAccent`
  and dark-mode keys, as its other pages do. A section without `accentFrom`
  leaves the deck in Slidetake's own colours, and a deck's own `accent:` still
  wins.

### Changed

- Slidetake 0.2.0, whose own colour is now terminal green rather than gold.

## [0.20.1] - 2026-10-27

### Fixed

- The vendored Slidetake is now the npm release `slidetake@0.1.1` byte for byte.
  v0.20.0 shipped a local build of the same code whose banner still read 0.1.0.

### Changed

- `assets/slidetake/slidetake.js` is updated with `scripts/slidetake.sh update
  <version>`, which copies that release from npm, rather than by copying a
  build. The file's first line names its release, and the theme's checks fail
  if the file is not that release.

## [0.20.0] - 2026-10-26

### Added

- Slide pages can use [Slidetake](https://slidetake.com) instead of reveal.js: set
  `engine: slidetake` in a deck's frontmatter. The deck (reveal.js `---` / `--`
  markdown and plain heading decks both work) becomes a spatial deck with tree,
  radial, path and focus layouts, a camera and OBS recording, following the
  site's light/dark choice, with a link back to its section. Decks without the
  key keep reveal.js. Slidetake 0.1.1 is vendored at
  `assets/slidetake/slidetake.js` and served fingerprinted; update it by
  copying `dist/slidetake.js` from a Slidetake release.
- Slidetake decks are plain markdown with rich cards: `<!-- steps -->` before a
  list reveals one item per press; ` ```d2 `, ` ```dot `, ` ```echarts ` and
  ` ```svg ` blocks draw diagrams and charts in the site's light or dark
  palette; an image card lays itself out by the image's shape; a list of images
  under `<!-- steps -->` is a carousel; a YouTube link alone on a line embeds
  the video; `<!-- view: full -->` makes a card fill the screen.
- On the site a Slidetake deck opens as a viewer: no recording bar. Add `?obs`
  to the page's address for the camera and recording controls.

## [0.19.1] - 2026-10-16

### Fixed

- The mobile navigation menu in dark mode. The header's frosted-glass blur made
  it the containing block for the fixed nav drawer, so the closed drawer doubled
  the page's width on phones — sideways scroll, a zoomed-out page, and taps on
  the hamburger landing on the invisible drawer instead. The blur and scrim now
  sit on a layer behind the header, looking the same.

## [0.19.0] - 2026-10-12

### Added

- The newsletter sign-up card on book pages: under each chapter and the book's
  chapter list, with the confirmation welcome, for sections that configure a
  `subscribe` block, in the reader's blue rather than the section accent. The
  book layouts render their own document, so they had missed the card, its
  styles and its script.

## [0.18.0] - 2026-09-14

### Added

- Newsletter sign-up card (Kit), enabled per section with a `subscribe` block
  in `_index.md`. It appears on the section landing, under posts and via
  `{{< subscribe >}}`; see the README.

## [0.17.1] - 2026-09-06

### Added

- This changelog. Sites pin the theme by version, so there is now a record to
  read before bumping one; `v0.17.0` and earlier stay documented by commit
  history alone.
