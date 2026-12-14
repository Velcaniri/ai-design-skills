---
name: logo-design
description: Create, redesign, or critique logos, vector marks, wordmarks, and lockups. Use for Figma construction, identity variants, small-size checks, and SVG or transparent PNG delivery.
---

# Logo Design

Build an identity that is recognizable in one color, readable at its intended sizes, and easy to edit and export.

## Brief and direction

1. Confirm the exact name and spelling, audience, character, required uses, background colors, and delivery formats. Ask which parts of an existing identity must carry forward. When the brief is missing a minor detail, state the assumption and proceed.
2. Draft distinct silhouettes in one color. Choose the idea that best conveys the identity at a glance. Use one dominant motif and remove details that disappear at the smallest placement. For a redesign, explain what the new mark retains and what changes.
3. Choose the needed configurations from a primary lockup, a wordmark, and a standalone mark. A lockup fixes the relationship between symbol and type. Use a compact or simplified mark if the full lockup fails in square or small placements.

## Explore concepts and apply the identity

Write a one-sentence positioning statement before sketching. Explore distinct routes when the brief allows: a letterform with a meaningful cutout, a shape derived from the product's action, or a single metaphor tied to the audience. Compare them as plain silhouettes at the same size and explain which cue gives each one its meaning. Check whether the mark could be confused with directly relevant identities when references are available, and record the scope of that review.

Use the chosen geometry to proof one or two real applications such as a site header or label. Compare the full and compact lockups on those surfaces, record the switch point you actually checked, and keep presentation mockups separate from delivery artwork. Use only approved brand facts and assets when extending an existing system.

## Build in Figma

- Construct with primitives and edited vector paths. Name the layers by role. Keep the source curves, editable Boolean operands, and live type in the master. Use real cutouts for negative space that should show the underlying surface.
- Use as few anchor points as the silhouette needs. Inspect tangent continuity, joins, closed contours, and stray points. Compare optical centering and negative-space widths at actual size. Expand fragile strokes or flatten Boolean results in a separate export copy when the destination requires it.
- Pick a typeface with the right tone and permission for the intended use. Check specific letter pairs, word spacing, counters, and the alignment between the wordmark and mark. Record the family, weight, and any glyph edits. Keep text editable in the master even when shipping an outlined export.
- Build full-color, one-ink dark, and one-ink light versions from the same geometry. Recheck the reverse on its target background and adjust spacing if counters or gaps seem to close. Keep color swatches, clear-space guides, and mockups outside the export frames.
- Deliver the editable Figma source when requested and available. If Figma editing is unavailable, deliver an importable vector SVG and describe any assembly steps still needed in Figma.

## Check at delivery size

- Review the full lockup and standalone mark separately at 100% on the intended light and dark surfaces. Start with the smallest actual use. For an avatar or icon, 16, 24, and 32 px are useful probes when the placement is still unknown.
- Check that the silhouette is recognizable, openings stay clear, type remains readable, and square or circular crops preserve the mark. Enlarge or simplify the failing features, or switch to the symbol below the full lockup's minimum. Record the minimum size for each configuration you actually checked.
- For print, vinyl, or embroidery, check the physical size and ask the vendor for minimum gaps and line widths. A screen preview alone cannot establish how those processes will reproduce fine detail.

## Export and handoff

1. Use a named export frame for each deliverable, with clear space and intended aspect ratio. Remove its fill or hide the fill from exports. Keep background proof layers outside the export selection.
2. Export SVG with a matching `viewBox` and vector geometry. Outline the delivery wordmark to preserve its appearance without the font. Check for clipping, unintended background shapes, raster images, external dependencies, and lost knockouts. Open the SVG in a browser and reimport it when editable Figma geometry is part of the handoff.
3. Export transparent PNGs at the required pixel dimensions. Check that the outside and any true cutouts have alpha and that edges composite cleanly on contrasting surfaces.
4. Name files by mark or lockup, colorway, and PNG dimensions where useful. Include the editable master, color values, type details, and verified minimum sizes as appropriate. State which variants, placements, or production processes still need validation.

For review requests, give each finding as **What I see / Why it matters / Suggested change**. Prioritize changes that affect recognition, readability, and reproduction. Use `graphic-design` for layouts that apply an existing identity.

See the [worked cricket club redesign](../../../examples/logo-design.md) for a Figma build and export example.

## Review identity feedback across placements

Translate each brand comment into a visible criterion such as recognition at avatar size, wider letter spacing, or clearer reversal on a dark label. Compare alternatives with the same scale and background. Apply changes to the editable master before deriving the production variants, then check that the exports still share the intended silhouette and spacing. Keep a record of the placements and minimum sizes actually reviewed.
