# Happy New Year 2027

A New Year wish animation in a single HTML file, built with the Canvas 2D API. No libraries, no build step.

Inspired by a reel by uxpulkitgarg and pulkit.createz.

## Run

1. Open `happy-new-year-2027.html` in Chrome or Edge.
2. Type a name (optional, up to 30 characters).
3. Click **Begin** or press Enter.

An internet connection is needed only for Google Fonts. Offline, the browser uses fallback fonts.

## Controls

| Action | Control |
|---|---|
| Start | **Begin** button or Enter |
| Fullscreen | `F` (when the name box is not focused) |
| Watch again | **Replay** (appears after about 15 s) |
| Change the name | **New name** (appears with Replay) |

## Timeline

| Seconds | Scene |
|---|---|
| 0.35 – 3.65 | Wishes type out in different languages |
| 3.65 – 5.15 | Zoom out to a wall of wishes |
| 4.5 – 6.35 | Wall turns into a golden ball while the city rises |
| 6.4 – 12.3 | Fireworks, including a pink heart |
| 12.4 onwards | **2027** and "Happy New Year" with the name |

A small `new_year.py` panel types along at the bottom, with a counter that runs to 2,027.

## Customise

Edit these constants inside the `<script>` tag:

| Constant | What it changes |
|---|---|
| `L` | Greetings (60 languages) |
| `STARTS` | When each typed line begins |
| `SHOW` | Each firework: time, x, y, colour, size, heart shape |
| `SKY` | Skyline heights, left to right |
| `SRC` | Lines in the code panel |
| `CNT` | Counter speed |
