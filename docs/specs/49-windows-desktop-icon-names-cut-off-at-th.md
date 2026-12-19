# Design — #49 Desktop icon names fit

## Modules and files

- `examples/windows-svg/scene.ts`, function `buildWindowsScene`: the three `desktopIcon` calls ("MY PC", "RECYCLE", "NOTEPAD") move their `x` from 6 to 10. Nothing else in this file changes.
- `examples/windows-svg/components.test.ts`: one new `describe("desktop icons")` block holding the layout test.
- `examples/windows-svg/AGENTS.md`: re-stamp only if `bun run check` asks for it (`bun run agents:stamp examples/windows-svg`).
- Not touched: `components.ts` (`desktopIcon` keeps centring the name under the icon), `theme.ts`, `cursor-field.ts`, `main.ts`, `index.html`, every other example, `src/`.

## Interfaces and data shapes

No interface changes. The test reads the scene that `buildWindowsScene()` returns: `scene.layers[].entities[]`, each entity with `id` of the form `icon-<name>.icon.<index>` and `position.x` in cells (the left of a 1×1 cell, as `entitiesFromCells` in `components.ts` sets it). The left edge of the screen is cell x = 0.

## Steps

1. Write the test first (see Tests per step) and run it on `main`'s scene: it must fail, naming `icon-bin` and `icon-notepad` (their leftmost cell is at x = -1.25 today).
2. In `scene.ts`, set `x: 10` on all three `desktopIcon` calls. Why 10: the widest name ("RECYCLE", "NOTEPAD") measures 20.5 cells at scale 0.5, centred under a 6-cell icon it starts at `x + 3 - 10.25`; x = 10 puts it at 2.75 cells, more than the one cell of desktop the issue asks for, and keeps all three icons in one column. The names end at 23.25 cells, well left of the Notepad window at x = 32.
3. Update the layout sketch comment at the top of `scene.ts` only if it states the icon x (it does not today; leave it).
4. Run the test again: it passes. Run `bun test` and `bun run check`.
5. Take the before and after pictures (Tests per step) and put them in the PR's Verified section.

## Tests per step

- New test in `components.test.ts`, `describe("desktop icons")`, `it("every icon name starts at least one cell inside the left edge")`: build `buildWindowsScene()` (default dims) and also `buildWindowsScene({ id: "ui", cellSize: 4, width: 240, height: 135 })` (a 960×540 container) ; for each entity whose id starts with `icon-`, group by the part before the first `.`, take the smallest `position.x`, and expect it to be `>= 1` for each group. The failure message names the icon. The test must also check that all three groups were found (so it cannot pass on an empty scene), without pinning a total entity count.
- Pictures: `bun run build:windows` must succeed. Once the PR's test server is up (`fleet-hostcheck wait demo --pr <n>`), take `fleet-hostcheck page --url http://127.0.0.1:8700/try/LPettay/tessera/<n>/ --size 960x540@2 --shot after-960.png` and the same with `--size 1920x1080@1 --shot after-1920.png`. The before picture is the issue's own (the recording `docs/media/windows-cursor-field-demo.gif` shows "ECYCLE" and "OTEPAD"); put before and after side by side in the PR.
- Cursor still moves the pixels: `fleet-hostcheck page --url <same> --size 960x540@2 --touch --do drag:10,40,60,110 --do wait:100 --shot drag.png` shows icon pixels displaced, next to the still `after-960.png`.

## Reused and not reused

- Reused: `desktopIcon`'s centring and `measureText` stay as they are; the test follows the existing pattern in `components.test.ts` (plain `bun:test` describe/it with `measureText`-derived numbers).
- Not reused: no clamp inside `desktopIcon`. A clamp would hide a bad position instead of fixing it and would put a name off-centre under its icon; moving the column keeps every name centred.

## Budgets

- Diff: about 3 changed lines in `scene.ts` and about 30 added lines of test.
- `bun test examples/windows-svg` stays under a few seconds.
- No new dependency, no change to `src/index.ts`.

## Risks

- Names start on a fractional cell (2.75): `placeText` already handles fractional starts today ("MY PC" starts at 1.75), so no new rendering path. Not avoided further: the look is unchanged from today's centred names.
- The icon column moving 4 cells right changes the reel framing slightly: accepted, the issue asks that nothing else move, and the windows, taskbar, START button and clock keep their positions.
- A future wider name (more than about 26 cells at scale 0.5) would cross the left edge again: the new test catches it.
