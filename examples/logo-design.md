# Example — Logo Design

## Brief

Alderwick Cricket Club is fictional. Its imagined badge combines crossed bats, a ball, and a curved team name. The redesign should keep an immediate cricket cue and work on scorecards, team avatars, and a cap. The assets for this example use original geometry.

## Design direction

Use three stumps and two bails as a knockout in a circular field. The circle reads as a ball and fits a round avatar crop. The wicket carries the cricket cue in one ink. Move the club name into a separate horizontal lockup so the symbol can stand on its own at small sizes.

Use deep green `#123B35` for the primary mark on light surfaces, black `#000000` for one-ink printing on light stock, and white `#FFFFFF` for the reverse. The wicket stays transparent in all three. Use a warm off-white such as `#F5F0E6` as a proof surface.

## Build in Figma

1. Make a 96 × 96 px frame with its background fill removed. Draw an 84 px circle at (6, 6).
2. Above the circle, make three 8 × 31 px rectangles at (27, 42), (44, 42), and (61, 42). Make two 18 × 7 px rectangles at (27, 29) and (51, 29) for the bails. Select all six shapes and use **Subtract selection**, with the circle as the bottom layer. Name the resulting group `Wicket mark` and leave its parts editable. The included SVG represents the same shape as a compound path.
3. For a horizontal lockup, set **ALDERWICK** in a sturdy sans serif such as Barlow Semi Condensed Bold. Start at 36 px. Set **CRICKET CLUB** below in the same family, starting at 18 px in SemiBold. Left-align both lines, then adjust the spacing around the letter pairs in the actual name. Align the two-line block optically to the mark with a starting gap of 12 px from the circle's edge. Keep this typography live in the master and outline the SVG delivery copy.
4. Duplicate the lockup and symbol frames for the black and white versions, preserving the knockout and the export bounds. Check the reverse on a dark surface before export.

## Size and export checks

| Use | Start here | Pass condition |
|---|---|---|
| Avatar and scoreboard | Render the symbol at 32, 24, and 16 px at 100%. Use 24 px as the initial target and 16 px as a stress test. | Three stumps and both bails stay distinct. The circle fits the avatar crop with breathing room. If 16 px fails, widen the bail gap or use a simplified variant and retest. |
| Scorecard or web header | Proof the lockup at 240 and 160 px wide on the intended surface. | Both lines are readable at the placement size. Switch to the mark if the club descriptor becomes hard to read. |
| Cap embroidery | Ask the vendor for minimum gap and stitch widths and request a sew-out at the intended physical size. | The wicket openings stay clear and the silhouette remains round on fabric. |

Export the mark and finished lockup as SVG and transparent PNG in their applicable colorways. Use a name such as `alderwick-lockup-white.svg` or `alderwick-mark-green-96px.png`. Keep the SVG artwork editable as vector paths and confirm that the PNG's background and wicket openings both show the surface below.

### Sample assets

- [Editable primary mark SVG](assets/alderwick-mark-green.svg)
- [Transparent 96 × 96 PNG](assets/alderwick-mark-green-96px.png)

The primary symbol retained clear bails and stump openings in raster proofs at 32 and 24 px. At 16 px the stump openings had no fully transparent interior pixels in the sampled row, so use 24 px as the tested digital minimum for this sample. Confirm it on the target surface. The lockup dimensions and embroidery checks are starting points for the Figma exercise. For Figma controls, see the [Boolean operations guide](https://help.figma.com/hc/en-us/articles/360039957534-Boolean-operations) and the [export formats and settings guide](https://help.figma.com/hc/en-us/articles/13402894554519-Export-formats-and-settings-for-static-designs).
