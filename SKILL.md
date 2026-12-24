# WebGL Breathing, Bust Physics and Blink for Static Character Images

## Core method

- Render one character image as a single WebGL1 texture on a full-screen quad and warp UV coordinates in the fragment shader. Never stack a moving copy of the image over the original.
- Drive displacement from a weight mask texture with three channels. Use R for the left bust weight, G for the right bust weight and B for the upper-body breathing weight.
- Generate the mask procedurally with smooth Gaussian falloffs when poses share roughly the same composition. Tune the bust centre per pose variant when the chest position shifts.
- Keep arms, hands, hair edges, wings, tail and background at weight zero so only the intended region moves.
- Keep weight nearly uniform across hard clothing edges such as lace trim, so the edge travels with the chest instead of being stretched or doubled.
- Fade weight to zero in skin, fabric or empty space outside the edge, never across the edge itself.

## Bust spring physics

- Run two independent springs, one per side, with a small phase and amplitude difference on the right side so the motion does not look mechanically mirrored.
- Start from the proven parameters stiffness 36, damping 3.6, tap impulse 48 and breathing drive about 6.8px at phone display size. Scale pixel values by the cover-fit display ratio, not by raw texture size.
- Integrate the spring at a fixed timestep of 120 steps per second and interpolate for rendering, so frame-rate jitter does not make the bounce stutter.
- Add squash by coupling vertical displacement to a small horizontal scale change, wider when rising and narrower when falling, within about minus 6.5 percent to plus 9.5 percent.
- Clamp displacement softly below about 3.5 percent of image width. Larger warps stretch fine detail such as lace into visible smearing.
- Preserve the user's approved amplitude when fixing artifacts. Change masks, edges and integration first, and state parameter values before and after as evidence.

## Breathing

- Put breathing in the shader through the B channel upper-body mask. Displace torso and shoulder pixels gently upward and outward on inhale, with background weight locked at zero.
- Never scale the whole canvas or wrapper for breathing when the background is baked into the character image, because the room then visibly grows and shrinks.
- Use a period near 4.2 seconds and grade amplitude by mood, slower and smaller for sleepy states, larger for excited states.
- Delay the bust spring response slightly behind the breath cycle so the chest settles after the torso rises.
- Keep any remaining CSS sway tiny, about plus or minus 0.35 degrees, with transform origin at bottom centre.

## Interaction and transitions

- Trigger a bust impulse on body tap, stronger than face or accessory taps, with body multiplier near 2.8 (raised ~50% from 1.9 after phone feedback that tap jiggle was too subtle; face 1.1, wings/accessories 1.6, double-tap 1.8). Increase bust impulse, not whole-body movement.
- Run one visual sequence at a time under a single lock covering taps, chat emotion changes and idle pose rotation. Queue only the latest tap during the lock and never stack impulses.
- Hold a tapped pose at least ~4.2 seconds before the next pose change (auto-return to neutral at ~5.0 s); shorter holds made poses flip away in under a second. Queue only the latest tap during the hold. Keep body-movement suppression to ~2.0 s so jiggle stays readable.
- Change to exactly one neighbouring pose per tap in a fixed sequential order, with face and body from the same single image. Never sequence expression image then pose image then neutral image as separate steps, because face and body fall out of sync.
- Crossfade poses inside the shader between two textures and two masks with a smoothstep curve near 0.70 seconds, with a small settle scale from 1.006 to 1.0 on the incoming image.
- Reduce whole-body movement during tap sequences so the bust motion stays readable. Cancel nod bounce on tap, damp breathing and sway drive to about one third during the lock, and keep bust amplitude unchanged.
- Disable idle pose rotation for about 30 seconds after a tap.
- Give every button visible pressed feedback. A retry button must switch to a disabled spinner state with changed label immediately, then restore on failure.

## Blink (verified 2026-12-25, phone-tested)

The only reliable blink across many outfit / expression / pose variants is a **generated closed-eye version of every variant**, crossfaded **only inside a feathered face ellipse** in the same WebGL shader. Everything outside the ellipse stays pixel-static, so the whole screen never shifts, squeezes or zooms.

- Generate one closed-eye image per variant (outfit x expression x pose), referencing that exact variant, same framing/outfit/pose, both eyes fully closed, nothing else changed. Budget honestly: a 390-variant set cost about US$1.46 measured; do not promise a cheap shortcut. QA every batch on contact sheets: eyes closed, limb count, fingers, accessories not dropped.
- Upload closed variants as extra textures. Keep only current open, incoming crossfade and current closed textures on the GPU; load closed texture on variant change.
- Calibrate per variant, never one global value: measure open-vs-closed alignment (sx, sy, dx, dy) by robust face-crop search excluding the eye band, and record eye centre per variant. Closed images are typically ~2.4% narrower horizontally (sx about 1.024, sy 1.0) but individual variants differ (e.g. sx 1.016 / sy 0.994); a global correction makes those variants zoom or squeeze.
- Eye centre must cover both eyes: verify mask value is 1 at both eye positions. A mis-recorded centre turns blink into a one-eye wink (real case: centre off by ~0.03/0.04). Side poses need per-outfit eye positions; generic values were wrong.
- Shader: sample closed texture with the same breathing/jiggle displacement as the open texture, then apply per-variant calibration, then mix by blink amount x feathered ellipse mask (centre = eye centre, radii about 0.118 x 0.078 of image, smoothstep feather). Outside the mask output the open image unchanged; verify numerically that outside-mask pixel difference is ~0.
- Timing that passed phone test: blink every 2.8 s, closed hold about 130 ms, ease with dt x 22. Pause blink during variant crossfade; resume on the settled variant (every variant can blink, including expressions and poses).
- Test-page workflow is mandatory: standalone PIN-gated test page with selectors for every outfit / expression / pose, auto blink, hold-to-close, and manual dx/dy/scale sliders. User tests on phone; integrate into the main app only after explicit confirmation, then delete the test page and verify 404. Check JS syntax before seeding; a duplicate declaration once blanked the test page.

## Mobile and iOS rules

- Cap device pixel ratio at 2. Full DPR 3 full-screen canvases plus large textures risk memory jetsam, black screens and PWA crashes.
- Use WebGL1 for maximum iOS Safari compatibility. Set CLAMP_TO_EDGE wrapping and LINEAR filtering, because non-power-of-two textures with mipmaps render black in WebGL1.
- Keep only the current texture and the incoming crossfade texture on the GPU. Upload variants on demand instead of holding every variant in GPU memory.
- Handle webglcontextlost and webglcontextrestored, re-upload the current variant after restore, and show a plain image fallback whenever WebGL is unavailable or the context is lost.
- Clamp physics delta time to 33ms so returning from background does not explode the spring.
- Strip or normalise colour profiles to sRGB to avoid skin-tone shifts on Display P3 screens.
- Disable touch callout, text selection and overscroll on the stage so long-press and swipe gestures belong to the app.

## Workflow

- Build a standalone test page first and get the user's phone verdict before integrating into the main app. Sandbox and desktop checks do not prove iPhone behaviour.
- Batch asset uploads into as few approval cards as possible, state the maximum card count up front, and stop and repackage rather than exceed it.
- Verify uploads by size and hash against local files. A timed-out upload can leave a truncated asset that renders blank, so never trust the upload result alone.
- Bump asset version query strings and the service worker cache version together on every change, and keep them consistent across HTML, JS and CSS.
- Keep a known-good version ready to revert to in one step whenever trying a new rendering route.

## Failed routes, do not retry unchanged

- CSS ellipse-masked overlay copy of the same image moving over the base. The duplicated hard edge, such as lace trim, shows as ghosting double lines. Wider feathering makes it worse, smaller and lower masks become a waist blob, and dynamic opacity only hides it partly.
- Canvas 2D horizontal strip warp. It broke on iPhone with black blobs from leftover layers and then an invisible character, and it risks subpixel seams at Retina ratios.
- SVG displacement filters. Outlines split, Safari GPU support is unstable and 8-bit displacement bands on fine detail.
- Inpainted base plus bust cutout layer. The cutout captured part of the arm and displaced it, and repair marks show when the chest moves away.
- True Live2D from a single illustration through layer decomposition and auto-rigging. It worked technically but the user judged the presence poor, one model means one outfit and base pose, and the route was cancelled.
- Background-removal cutout over a separate background, tried with isnet-anime, isnet-general-use, u2net_human_seg, silueta and BEN2. Wings and tail get cut off, edges show white halo and severe pixel dog-teeth on phone even after erosion, feathering and defringing. BEN2 kept wings and tail best but still failed edge quality. BiRefNet and RMBG-2.0 ran out of memory locally.
- Blink by patching / eye-band crop overlay of a closed-eye image. Face size/position differs between open and closed generations, so the face appears to shrink; narrower feathered bands were worse, and blush/skin-tone mismatch stops the patch blending naturally.
- Blink by full-image crossfade to the closed-eye variant. The whole screen shifts / squeezes horizontally (~2.5% narrower closed image) even after global calibration; per-variant calibration alone still left slight whole-screen shift. Restrict crossfade to the feathered face ellipse instead.
- Blink by shader-drawn eyelid lines / UV squash / same-image inpaint over the iris. Judged very poor on phone: artificial lines, wrong skin, deformed eyes. Do not retry.
- Blink only on the neutral main image, pausing on expressions/poses. Acceptable fallback, but expressions that never return to neutral mean no blink at all; return to neutral after ~8 s (sleepy ~12 s) if using this fallback.
- Generated inhale frames crossfaded for breathing. The result read as waist blur rather than chest rise and was rejected.

## QA checklist

- View a rest versus peak-displacement comparison sheet yourself before claiming quality. Check single clean clothing edges, no ghosting, no waist blob, arms and hair unmoved, background static.
- Count limbs and check connections on every generated variant used, and check fingers individually on close-up frames.
- Test on the user's phone for tap lock timing, queued taps, pose sync, blink on every variant class (main / expression / pose, including side pose and any regenerated outfit), download or share behaviour and background stillness during breathing. Blink must not shift, squeeze or zoom the screen, and both eyes must close.
- Confirm downloads never navigate away from the app on iOS. Use the system share sheet with files, falling back to an in-app viewer with a close button.
- Report honestly what was verified, what only passed sandbox checks and what still needs phone confirmation.
