# Motion production playbook

## Plan the beats

Write a one-line concept and a beat table with start and end, focal element, action, framing, exact on-screen copy, sound cue and transition. Sketch the opening, turning point and final hold before animating. Use one visual focus per beat. Keep labels still while viewers read. Test playback muted and use accents, silence or spoken emphasis where timing serves the intent. For exports, review framing at the actual delivery ratio and frame rate.

Choose the visual treatment through material, shape, typography and motion behavior. Flat explainer graphics can use restrained shapes and eased settling. A paper cutout can use stepped poses and consistent shadows. Kinetic type can land on spoken emphasis and then hold. For a continuous piece, carry a recognizable motif through changes in scale or role. For a loop, inspect multiple cycles including the seam.

## Translate a prototype into code

1. Read the static hierarchy, layout and assets alongside the animation inventory. Record stable element IDs and exact motion values when available. Use the motion data for tracks and the design data for structure.
2. Map every track to its actual element. Prefer the exact instance ID, then resolve a shared component only if the instance is absent. Apply unique motion at the instance boundary. Note unsupported tracks explicitly.
3. Use a shared timeline for coordinated layers. Preserve pivots, masks and the order of transforms. Put layout, static transforms and animated transforms on separate layers when they conflict.
4. For staggered copy, record grouping, ordering, start offset, inter-group gap and active duration. Compute the last group's end as start plus its ordering offset plus group duration. Count a delay once and expose the complete text to assistive technology.
5. Wire motion to the actual UI state. Specify enter, exit, interrupt, re-entry and reduced motion. Verify that quick consecutive actions reach the expected state without jumping focus or leaving an invisible control in the tab order.

## Worked example · filter results

| Cue | Full motion | Reduced motion |
|---|---|---|
| Select a filter | Update the selected control and show loading if results are pending | Same state and loading feedback |
| Results arrive | Fade the new results in over roughly 160 ms and preserve the scroll position where practical | Show results immediately |
| Change filter again before results arrive | Cancel the old visual sequence and apply only the latest results | Same latest-result behavior |
| Request fails | Keep the selected filter visible and show an inline retry action | Same recovery and focus behavior |

The duration is a prototype value. Check keyboard activation, rapid filter changes, empty results, errors, slow responses and operation on the target device.

## Review the rendered result

Inspect the first readable frame, peak movement, settled state and exit. Compare the reference with the actual viewport and media. Review a contact sheet for composition and play the clip for pacing, sync and continuity. For web motion, inspect input responsiveness and fallbacks on target devices. For flashing effects, assess the delivered content itself, including what viewers see with motion preferences enabled.
