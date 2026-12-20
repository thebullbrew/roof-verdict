# The Roof Verdict

![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/roof-verdict/
**Repo:** https://github.com/thebullbrew/roof-verdict

## What it does

A roofer sells roofs. The Roof Verdict prices the leak you have not had yet. Enter your roof's age and expected life, your active leaks, what one major interior leak would cost, and the four quotes you are actually holding — repair, overlay (second layer), tear-off and reshingle, and standing-seam metal. It returns one present-value number per road, a plain-spoken seal (REPAIR & HOLD / OVERLAY IT / TEAR IT OFF / GO METAL / CLOSE CALL / INSPECT FIRST), the chance of at least one major leak if you just keep patching, a break-even tear-off quote to negotiate against, and a sensitivity table showing whether the winner survives the range of quotes real roofers actually give.

For homeowners and landlords staring at a 15-to-25-year-old roof and a sales pitch.

## The method behind it

- **Leak risk is priced, not vibes.** Annual leak probability rises non-linearly as the roof's age passes 55% of its expected life, plus a loading for leaks already active. Only 55% of leaks are modelled as major interior-damage events — the rest are stains and buckets.
- **Every road pays the same honest bill:** upfront quote + discounted annual maintenance + discounted expected leak damage over your hold.
- **New roofs get a resale credit** — the quote, times your recovery percentage, scaled by the share of the new roof's life still left when you sell, discounted back. A 50-year metal roof on a 3-year hold is a gift to the next owner, and the math says so.
- **The repair road gets no credit and no mercy:** the old clock keeps ticking, with a 40% risk cut only for the years the repair is warrantied to buy.
- **INSPECT FIRST overrides the math** when a roof is 20+ years old and nobody qualified has looked at it. Numbers built on an age and a ceiling stain are guesses in a suit.
- **Break-even tear-off quote** is solved by binary search: the exact quote at which tear-off stops beating the best other road.

## How to run

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Works offline as a PWA after first load. Cases save to your browser's local storage only — nothing leaves the device.

*Dark aesthetic variation 5 — Noir Marble.*
