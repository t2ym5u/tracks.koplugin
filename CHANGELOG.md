# Changelog

All notable changes to this project will be documented in this file.

## [1.3.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.3.0] - 2026-12-09

### Added
- "Zoom in on the board" in the menu when the grid's cells are under 7 mm,
  which happens with the largest grids in landscape (10×10: 5.9 mm): a part of
  the board drawn bigger (cells about 9 mm), moved by dragging (game-common's
  `board_zoom.lua`). Smaller grids, and the board with the zoom off, draw
  exactly as before. The column clues (top) and the row clues (right) stay in
  view, and Hint moves the view onto its cell.

### Fixed
- Taps, holds, Undo, Clear and Show solution repainted the board widget
  alone instead of the screen (a board is not a window, so only the status
  line update made them show); `test_refresh_spec.lua`
  checks it.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.


## [1.2.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved, best time per size and level, and
  the streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.1.8] - 2026-12-09

### Fixed
- The undo history saved with the game is bounded to the last 200 moves, like
  the rest of the collection's: it no longer grows the settings file (and
  every save) without limit over a long game. A game saved by an older
  version loads with its 200 most recent moves.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.


## [1.1.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.1.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.1.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.1.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.1.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.1.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.1.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.1.0] - 2026-11-05

### Changed
- Hard no longer needs trial and error. It used to need one-step "what
  if" trials at a loose end (assume a rail, see it break), which is
  guessing. Hard now uses the same reasoning as Medium (piece rules, line
  counts, no closed loop), only much more of the loop reasoning: on 100
  grids per size, 3.3 such steps on average at 6×6 (Medium: 1), 6.0 at
  10×10 (Medium: 2.2). Medium now has a ceiling on those steps, so the
  two levels no longer overlap.
- 10×10 Hard builds much faster: under 0.03 s on a desktop at worst (about
  0.6 s on a Kobo), from up to 0.27 s (about 7 s on a Kobo).
- Medium and Hard grids differ from those of earlier versions, so the
  Daily Challenge puzzle changes once for those levels.

## [1.0.5] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.0.4] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.0.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: Train Tracks on 6×6 to 10×10 grids, Easy / Medium / Hard.
- Generator with a tiered deductive solver; every puzzle has exactly one
  solution, checked again by an exhaustive count before it is shown.
- Tap-to-select, tap-a-neighbour to lay or lift rails; hold to mark a cell
  empty. Given pieces are locked.
- Hint (two taps), Undo, Clear, Show / Hide solution, timer, auto-save.
- Fast generation: under 0.1 s worst case at 10×10 Hard on a desktop (trials
  resume where the last one paid off and skip repeats, the solve picks up
  from the stuck position when a given is added, and the uniqueness count has
  a node budget). A progress bar shows when generation takes longer.
- Generation is a pure function of the random seed (no clock-based limits),
  so the Daily Challenge is the same everywhere.
- English, French, Spanish and German strings.
