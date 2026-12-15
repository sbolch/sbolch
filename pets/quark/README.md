# Quark

Quark is a silver-blue alien developer duck with layered feathers, cyan antennae, a quilted navy utility vest, and an orange chili badge. The rebuilt sprite uses a painted finish and continuous dark violet eyes with violet reflections. The eyelids close naturally during blinks. Quark types with both wings on a laptop supported by a fold-out tray. During review, Quark holds a rectangular inspection scanner with a dark sensor window and onboard status lights.

![Original and rebuilt Quark, side by side](previews/original-vs-rebuilt-scanner.png)

- [Original and rebuilt in motion](previews/original-vs-rebuilt-scanner.webp)
- [ChatGPT sprite sheet](spritesheet.png) · [Character artwork](artwork.png)
- [All animations](previews/all-states.gif) · [Animation video](previews/all-states.mp4) · [Contact sheet](previews/contact-sheet.png)
- [Idle](previews/idle.gif) · [Run right](previews/running-right.gif) · [Run left](previews/running-left.gif) · [Wave](previews/waving.gif) · [Jump](previews/jumping.gif) · [Setback and recovery](previews/setback-recovery.gif) · [Waiting](previews/waiting.gif) · [Typing](previews/typing.gif) · [Review scan](previews/review.gif)
- [Eye close-ups](previews/eye-palette.png) · [Blink close-up](previews/blink-close-up.gif)
- [Gaze loop](previews/look-loop.gif) · [Labeled gaze directions](previews/look-directions.png) · [Idle-to-jump transition](previews/idle-jump-idle.gif)
- [Pet metadata](pet.json) · [Validation reports](validation/) · [File checksums](checksums.json)

The transparent ChatGPT v2 PNG measures 1536 × 2288 pixels and contains 73 frames in 192 × 208 pixel cells. The first nine rows contain idle, running right, running left, waving, jumping, setback, waiting, active work, and review. The final two rows contain 16 clockwise gaze directions, starting at up and advancing in 22.5-degree steps. Unused cells are transparent.

The package uses the registered ChatGPT pet ID recorded in the metadata. It passed the ChatGPT Pets validator. The direction report records subtle intermediate angles and the continuity report notes larger visual changes near the up and down cardinals.
