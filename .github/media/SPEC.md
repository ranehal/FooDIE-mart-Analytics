# FooDIE-Mart Analytics: launch film spec

**Goal.** Make a shopper distrust a single price ticket.

**Idea.** A supermarket aisle in 3D with today's real prices, then one ticket that is swapped again and again.

## Output

1920 × 1080, 30 fps, 20.2 s (606 frames), H.264 with AAC sound, no voiceover. Built as HTML with a paused GSAP timeline and rendered frame by frame with HyperFrames.

## Time

Music at 121.85 BPM: one beat is 0.492 s, or 14.8 frames. Cuts and landings are placed against that beat.

## Look

- Shelf red `#c8102e`, ticket yellow `#ffdf00`, black, white
- Anton for tickets, Work Sans 800 for dates
- Perspective 1500 px; products stand 90 px behind the shelf edge

## Motion

- The camera dollies along x and turns from -46° to -14°, `power2.out`, 3.4 s
- A ticket flips from -70° around its top edge in 0.16 s, twice per beat
- Wipes run along the aisle, left to right or right to left
- Titles stand still once they have landed; the end card holds

## Shots

| Time | Frames | What happens |
|---|---|---|
| 0 to 3.2 s | 0 to 95 | Down the aisle. "7,357 price tickets." |
| 3.2 to 8 s | 96 to 239 | Tabasco Green: ten tickets from ৳485 to ৳225 |
| 8 to 12.3 s | 240 to 368 | Second dolly. "2,983 are at their lowest." |
| 12.3 to 15 s | 369 to 449 | Potol: ৳25 in September, ৳65 now. "Wait." |
| 15 to 17.2 s | 450 to 515 | Real dashboard |
| 17.2 to 20.2 s | 516 to 605 | The last ticket flips down: end card |

## Not allowed

No shopping trolleys, no lens flare, no people. No dark void with a glow, no purple gradient, no invented numbers or reviews.

## Facts

- Every price, date and total comes from this repo's own recorded data. The dashboard on screen is the live page.
- A price counts as a low only if it has been at least 3% and ৳1 higher before.

## Sound

Music: Mixkit, free licence. Effects: Pixabay licence. The sounds sit on visible actions.
