# TacticDraw

A football tactics board that runs in the browser. Place players, draw what happens next, mark the spaces that matter and export the result as an image for a report or presentation.

![TacticDraw with two teams, passes, runs and marked areas on the pitch](preview.png)

## What you can do

- **Place players and the ball.** Drag them onto the pitch. Double-click a player to change the label, up to four characters, in Latin or Cyrillic.
- **Draw movement.** Each action has its own line: solid for a run, dashed for a pass, wavy for a dribble, and a line ending in a dot for a shot. Movements start from a player or the ball.
- **Mark areas.** Draw a rectangle or triangle, then drag it to move it or pull its corners to reshape it.
- **Move things together.** Drag across the pitch to select players, the ball, arrows and areas, then move them as one block.
- **Export.** Save the board as a double-resolution PNG, without selection marks.

## Shortcuts

| Key | Action |
| --- | --- |
| `R` | Run |
| `P` | Pass |
| `D` | Dribble |
| `S` | Shoot |
| `Esc` | Back to Select |
| `Shift` + click | Add or remove an item from the selection |
| `Delete` / `Backspace` | Delete the selection |
| `Ctrl` / `Cmd` + `Z` | Undo |

## The pitch

The two shades of green are more than a mowing pattern. They follow the positional-play grid: five lanes (wings, half-spaces and centre), set by the edges of the penalty and goal areas, crossed by six depth zones. You can judge spacing without extra lines on the board.

## Good to know

- Boards are not saved between visits. Export before you close or reload the page.
- The layout adapts to tablets and phones, with the tools below the pitch.

## Built with

Plain HTML, CSS, JavaScript and SVG in a single file, with no dependencies and no build step. The typeface is [Sofia Sans Semi Condensed](https://github.com/lettersoup/Sofia-Sans), embedded under the SIL Open Font License 1.1.

Designed by [Duško Stamenić](https://duskostamenic.com).
