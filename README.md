# F420 stitch designer

A browser-based designer for the My Custom Stitch function on the Brother F420 sewing machine. It is one HTML file of plain JavaScript, with no build step and no server.

The F420 can't receive stitches from a computer, so you design here and then key the coordinates into the machine. The page steps you through them one point at a time.

Written entirely by claude with three prompts:
- i feel like you could do a better job, doing something specific for the f420 and entirely in js with some export/import functionality and in-browser saves
- put a little help question marks nex tto things and have flyouts for explanations
- actually, lets have a drop down at the top for a couple of different colour profiles

## Features

- Draw and drag points on a grid 14 steps wide and 70 long
- Single or triple stitching for each segment
- Trace over a picture
- Live preview of the repeating stitch
- Checks for repeats that don't line up, doubled points and long segments
- Undo, redo, mirror, flip, split and nudge
- Import JSON, CSV or plain text; export JSON, CSV or SVG
- Saves in your browser with localStorage
- Help flyouts beside the controls
- Example animal stitches

## Run it

Open `index.html` in a browser.

To host it on GitHub Pages, go to **Settings > Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.

## Text format

Each pair is `length,width`. Add `t` for triple stitching into that point:

    0,0 5,0 6,1t 4,2t

## Shortcuts

| Key | Action |
|---|---|
| D / E | Draw / Edit |
| S / T | Single / Triple |
| [ / ] | Previous / next point |
| Arrow keys | Nudge the selection, with the grid focused |
| Delete | Delete the selection |
| Ctrl or Cmd + Z | Undo (add Shift to redo) |

## Limits

- The 0.5 mm grid step is an estimate. Sew a test, measure it, and set the real value under Adjust.
- The 70-step length comes from the longest sample in the manual, which states no limit for length or number of points.
- The example stitches have not been sewn yet. Test on scrap fabric first.
- Saves stay in one browser on one device. Export a backup to keep or move them.

This is an unofficial project, not affiliated with or endorsed by Brother.

## Licence

MIT. See [LICENSE](LICENSE).
