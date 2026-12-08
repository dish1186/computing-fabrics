# Crowd Signal

Computing Fabrics final project: a knit wristband (accelerometer + temperature fiber, capacitive yarn) that classifies how the wearer is moving and drives generative concert visuals.

## What's here

| Folder | What it is |
| --- | --- |
| `live/` | The live demo visuals. Driven by the wristband over Web Serial, or by the keyboard for testing. |
| `floor/` | Speculative crowd view: a simulated set on a top-down floor of wristbands, timed to the Funhouse remix (4:07), driving the same visuals. |
| `diagrams/` | Lo-fi SVG diagrams for the slides (drag into Figma). |

Both pages are single HTML files with no build step. p5.js and the fonts load from CDNs.

## Run it

- **Quickest:** double-click `live/index.html` or `floor/index.html` to open it in Chrome.
- **Shared link:** turn on GitHub Pages (Settings → Pages → Deploy from branch → `main`, `/ (root)`). The pages then live at `https://<user>.github.io/<repo>/live/` and `/floor/`.

## Live visuals controls (`live/`)

| Key | Action |
| --- | --- |
| `1` `2` `3` `4` | Still, Sway, Clap, Raised arm |
| `S` | Simulated sync between the two bands on/off (most visible on Sway) |
| `Space` | Squeeze trigger |
| `A` | Auto mode on/off |
| `M` | Play or pause the song (Funhouse remix, loops) |
| `H` | Hide the on-screen UI |

The two wearers are the two halves of the mirrored horizon in Sway, plus a soft glow each. Out of sync, the halves sway apart and the mirror breaks; in sync, the mirror closes and the glows merge. The corner readout shows a **Sync** score (correlation of the two sway signals over the last 3 s, counted only while both are moving).

### Connecting the wristbands

Click **Connect band 1**, then **Connect band 2** (Chrome only, needs the local file or the GitHub Pages link). Each Feather sends lines at **115200 baud**:

```
P,id,still,sway,clap,raised,touch    predictions, a few times a second
M,id,value                            sway signal, about 50 times a second
```

- `id` is `0` or `1`.
- The four class probabilities can be any non-negative numbers; the page normalizes them.
- `touch` is 0 or 1 from the capacitive yarn; a change from 0 to 1 fires the squeeze burst.
- `value` is the side-to-side acceleration (any consistent unit, gravity removed if possible). Sync only needs both bands to send the same kind of signal.
- A plain `still,sway,clap,raised,touch` line still works and counts as that port's band.

Arduino sketch outline:

```cpp
// every 20 ms
Serial.print("M,0,"); Serial.println(ax - axMean);
// every 300 ms, after running the model
Serial.print("P,0,");
for (int i = 0; i < 4; i++) { Serial.print(probs[i], 3); Serial.print(","); }
Serial.println(touchRead(CAP_PIN) > TOUCH_THRESHOLD ? 1 : 0);
```

## Where to tweak the look

Everything visual is in the `FRAG` shader string inside each `index.html`:

- `pond()` is the color palette in `live/` (night water → dusty blue → periwinkle → sand → lotus pink → lavender → pale chrome). `floor/` still uses the older `ramp()` palette.
- `blobs()` makes the liquid, hard-edged shapes; the threshold `0.495, 0.515` sets how sharp their edges are.
- Each `if (uW.x/y/z/w > 0.01)` block is one state: still, sway, clap, raised.
- The last lines of `main()` set the grain (`* 0.13`) and vignette (`0.6`).
- `BPM` near the top of the script sets the beat.
- The two-person glow is the `TWO BANDS` block at the end of `scene()`; `computeSync()` in the script sets how sync is scored.

The crowd simulator's set is the `KEYS` list in `floor/index.html`: each row is a time in seconds, the class mix `[still, sway, clap, raised]`, and the squeeze rate. The times follow the song (`live/funhouse-remix.mp3`, 129 BPM): drops at 0:23, 1:07 and 2:07, a near-silent breakdown from 2:36 to 2:50. While the song plays it drives the clock and the beat; `M` or the Music button mutes it and the set keeps running on its own clock. The song starts on the first click or key press, because browsers block sound before that.

Scroll down on `floor/` for the sleeve's sensor output. **Connect Feather (USB)** opens the Feather's serial port (Chrome or Edge, 115200 baud) and shows the class probabilities, the capacitive squeeze, the sway signal and the raw lines. It reads the same `P,…` and `M,…` lines as `live/`. While connected, the real sleeve joins the simulated crowd as the ringed glow marked LIVE SLEEVE.

The **Density** slider sets bands on a 20 × 12 m floor. Above 4 people/m² the crowd locks into slow collective orbits (~18 s period, after Gu et al., *Nature* 2025, "Emergence of collective oscillations in massive human crowds"), and the screen visuals twist with them. `AREA`, `RHO_STAR` and `OMEGA` near the top of the script control this.
