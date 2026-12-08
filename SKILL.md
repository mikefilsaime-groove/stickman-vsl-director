---
name: stickman-vsl-director
description: Turn any video sales letter, narration, script, transcript, or voiceover into a timed slide-by-slide stickman explainer with a required choice between Simple & Cute and Full-Color & Expressive art direction. Use for VSL image planning, “voiceover reads on this image” manifests, facial-expression direction, 2×2 grids, comparison panels, timelines, infographic concepts, Google Nano Banana 3 image generation through GenMedia (`google/nano-banana-3` and `google/nano-banana-3/edit`) by default, optional alternate models (GPT Image 2 via Codex, SeedDream 5.0, FLUX, or another chosen model), and frame-verified constant-frame-rate video rendering synchronized to audio.
---

# Stickman VSL Director

Create an original slide sequence that matches the reference's cadence, composition system, expression language, and flat hand-drawn stickman direction. Treat every image as a numbered slide with explicit voiceover ownership.

## Load the direction

Read both references before planning:

- `references/style-bible.md` for style, expression, concept, layout, prompting, and QA rules.
- `references/reference-calibration.md` for measured pacing and narration/image ratios.
- `references/art-direction-profiles.md` for the mandatory visual-direction choice and profile-specific prompt blocks.
- `references/style-atlas/reference-atlas.md` before Full-Color & Expressive image generation so the correct visual references are attached without loading the full atlas unnecessarily.

Read `references/production-contract.md` before generating images, handing off to GenMedia, or rendering a slideshow.

## Establish the requested scope

Infer the narrowest useful scope from the request:

1. **Analyze only:** measure a new reference video and report its visual grammar.
2. **Plan only:** create a timed, fully art-directed manifest and prompts without paid generation.
3. **Generate:** create the style anchor, proof slides, completed image batch, QA report, and timed storyboard review deck; then stop for user review.
4. **Produce:** only after explicit post-storyboard approval, record the approval and render the slide sequence with final voiceover audio.

Do not generate paid images or render a video when the user requested only a storyboard or prompt plan.

## Require the art-direction choice

For plan, generate, or produce scope, require one explicit profile before creating an art-directed manifest:

- `simple-cute`: warm cream backgrounds, restrained accents, blue rectangular torso, generous whitespace, softer cute expressions;
- `full-color-expressive`: saturated full-frame environments, true stick bodies, bigger reactions, denser storytelling, and more humor.

If the user has not already chosen, use the exact choice prompt in `references/art-direction-profiles.md`, include its public comparison link, and wait for the answer. Do not pick a default, infer a choice from the script, or blend the profiles. Analyze-only work does not require this gate.

Record the choice as `project.art_direction_profile` in `slide-manifest.json` and show it in `slide-manifest.md`, the style anchor, QA report, and storyboard review deck.

## Normalize inputs

Collect or infer:

- script or transcript;
- final voiceover audio, word timestamps, target duration, or permission to estimate;
- project title and output folder;
- image model override;
- any brand, character, palette, or content constraints.

Save the exact script as `source-script.txt`. Do not rewrite sales copy unless explicitly asked. Remove production notes from narration while preserving spoken wording.

Default to:

- 16:9, 1920×1080;
- 153.604 spoken words per minute;
- one image per 13.412 words;
- one image every 5.239 seconds;
- 11.453 images per minute;
- Google Nano Banana 3 (`google/nano-banana-3` for text-to-image and `google/nano-banana-3/edit` for style-anchor/reference-conditioned edits) through the local GenMedia CLI (`genmedia-nano-banana-3`).

## Build the timing skeleton

For script-only planning, run:

```bash
python3 scripts/plan_slides.py \
  --script /absolute/path/source-script.txt \
  --output-dir /absolute/path/project \
  --title "Project title" \
  --art-direction-profile "simple-cute" \
  --art-direction-selection-note "User selected Option 1 — Simple & Cute." \
  --model "nano-banana-3" \
  --generation-route "genmedia-nano-banana-3"
```

Pass `--duration SECONDS` when the user supplies a target length. Pass `--target-slides N` only when the user explicitly specifies an image count.

For final audio, obtain word-level timestamps with the available transcription/alignment workflow. Normalize those words to the exact script, then pass a JSON list containing `start` and `end` for every token through `--timed-words`. Treat final audio timing as authoritative.

Do not cut mechanically at every sentence. Cut when the visible claim, location, time, comparison, example, mechanism, or emotional beat changes.

## Art-direct every slide

Open the generated manifest and replace every placeholder. For each slide:

1. Quote the exact `voiceover_reads_on_this_image` span.
2. Classify its narrative function.
3. State the smallest visual concept that communicates the line.
4. Select a layout from the style bible.
5. Direct the primary face, gaze, pose, and gesture.
6. Record recurring character, location, animal, and prop continuity.
7. List exact short labels or use no text.
8. Write a complete model-neutral image prompt using the style-bible prompt skeleton.

Use one or two slides for most sentences. Allow three or more only when a long sentence contains multiple visible actions, examples, stages, or a major payoff. Let one image carry one or two short sentences; let a strong diagram carry three or four only when all lines explain the same concept.

Use a deliberate composition rhythm:

- concrete action or emotion → single scene or reaction close-up;
- two states → split comparison;
- three or four examples/stages → sequence or 2×2 grid;
- cause/evidence → diagram or board;
- time → timeline/progression;
- place/origins → map;
- abstract idea → physical metaphor;
- closing payoff → simple emotional frame with longer hold.

Preserve the exact heading **Voiceover reads on this image** in the readable manifest.

## Route the selected visual reference pack

Before the first image-generation call, read `references/art-direction-profiles.md` and obey the selected profile.

- For `simple-cute`, always attach `references/art-direction-profiles/simple-cute-style-anchor.jpg`. Keep the cream stage, blue rectangular torso, restrained color, and low density stable.
- For `full-color-expressive`, attach `references/art-direction-profiles/full-color-expressive-style-anchor.jpg`, then follow `references/style-atlas/reference-atlas.md` and add only the 1–3 most relevant atlas references.
- Never attach the Full-Color atlas to a Simple & Cute generation; it will pull the model toward saturated backgrounds and thin stick torsos.
- Prefer 1–4 focused references per generation. Use a reference as art direction, not as a frame to reproduce literally.

Use references as art direction and continuity guidance. Generate a new original scene for the user's script; do not reproduce an individual source frame literally.

## Freeze continuity before batch generation

Create one project style anchor containing:

- protagonist and supporting character turnarounds;
- wolf/dog or subject variants;
- recurring props and locations;
- fixed palette and line weight;
- a 3×3 facial-expression grid.

Label the anchor with the selected profile internally and reject it if character construction or background allocation drifts into the other profile.

Generate three proof slides: a single scene, a 2×2 grid, and a diagram/timeline. Obtain approval before a large paid batch unless the user explicitly directs generation without a proof gate.

## Generate through GenMedia with Google Nano Banana 3 by default

Use the local GenMedia CLI with **Google Nano Banana 3** by default:

- Text-to-image (initial style anchor or unconditioned slides): `google/nano-banana-3`
- Image edit / style-anchor conditioned slides (multi-reference): `google/nano-banana-3/edit`
- Keep `limit_generations: true` (the default), `aspect_ratio: "16:9"`, `resolution: "1K"` (or `"2K"` when extra sharpness is needed; `4K`/`8K` cost more), and `output_format: "png"`.
- Measured Fal costs (Dec 8, 2026): `1K` text-to-image ~$0.045–$0.051, `2K` ~$0.070, `1K` edit ~$0.048.

Save each selected project image into the project `images/` folder as the stable manifest filename. Inspect the style anchor before using it as a reference and reuse it via `google/nano-banana-3/edit` (`image_urls`) across the batch so characters, line weight, and palette stay locked. Generate in small batches, then validate before continuing. Never expose GenMedia credentials.

If GenMedia is unavailable or unconfigured, report that blocker rather than silently switching models.

## Optional alternate models

All other providers remain selectable when the user explicitly requests one:

- **GPT Image 2 via Codex (`codex-built-in-image-gen`):** use Codex's built-in `image_gen` tool (one call per slide, saving each image into `images/`).
- **SeedDream 5.0 Pro, FLUX, Nano Banana Pro, GPT Image 1, or other GenMedia/fal models:** resolve aliases with `genmedia models` and inspect unfamiliar endpoints with `genmedia schema` before running them.

Nano Banana 2 and Nano Banana 2.1 are retired; any legacy manifest or CLI override referencing them maps transparently to Nano Banana 3 (`google/nano-banana-3` / `google/nano-banana-3/edit`). Keep one model for the project whenever possible to avoid cross-model style drift.

## Validate every result

Check concept clarity, expression, continuity, grid structure, selected-profile fidelity, palette, line style, labels, aspect ratio, safe margins, and unwanted text. Retry only failed slides. Preserve approved slide numbers and files.

Create `qa-report.md` listing each slide as approved, revised, or blocked. Do not mark the batch complete while any manifest field or required image is missing.

## Enforce the storyboard approval gate

Treat storyboard review as a mandatory human checkpoint before every video render, even when the initial request asks for end-to-end production or says to proceed automatically.

1. Finish and QA every numbered slide first.
2. Create a review deck or equivalent contact-sheet presentation that shows, for every slide:
   - the image;
   - slide number and exact in/out time;
   - the exact **Voiceover reads on this image** span;
   - the visual concept and layout.
3. Present the storyboard to the user and end the turn with this unambiguous request:

   **Please review the storyboard and tell me any changes you want. If none, reply: “I approve this storyboard for video rendering.”**

4. Do not render, queue, or begin composing the video in the storyboard-delivery turn.
5. If the user requests changes, revise only the affected slides, update timing when needed, regenerate the review deck, and ask for approval again.
6. Accept approval only from an explicit user response after the latest storyboard was presented. Do not infer approval from the original brief, prior general permission, silence, or a request to work autonomously.
7. After explicit approval, record it against the exact manifest before rendering:

```bash
python3 scripts/approve_storyboard.py \
  --manifest /absolute/path/project/slide-manifest.json \
  --confirm-user-approved \
  --approval-note "User explicitly approved the presented storyboard."
```

This creates `storyboard-approval.json` beside the manifest. Approval is invalidated automatically if the manifest changes; present the revised storyboard and obtain approval again.

## Render when requested

After all images pass QA **and** the user explicitly approves the presented storyboard, verify or render the direct-cut timeline:

```bash
python3 scripts/render_slideshow.py \
  --manifest /absolute/path/project/slide-manifest.json \
  --images-dir /absolute/path/project/images \
  --audio /absolute/path/voiceover.mp3 \
  --output /absolute/path/project/final-slideshow.mp4
```

Use `--check-only` to verify image completeness and timeline duration without rendering. Keep slides static and use hard cuts unless the user requests a different motion treatment.

The renderer requires a valid `storyboard-approval.json` for every actual render. It has no approval bypass. `--check-only` remains available before approval because it does not create a video.

Treat complete slide coverage as a non-negotiable render invariant:

- allocate an explicit integer frame range to every manifest slide at the target FPS;
- encode every slide as an independent CFR segment beginning with its own keyframe;
- concatenate verified segments without re-timing them;
- require `actual_video_frames == floor(manifest_duration × FPS)` and strict `30/1` CFR by default;
- decode and compare the start, midpoint, and end of every slide interval to its source image;
- require the keyframe count and source-image match count to equal the manifest slide count;
- run a full video/audio decode and write `final-slideshow.verification.json`.

The bundled renderer performs these checks automatically and exits nonzero before replacing the requested output when any invariant fails. Never deliver a render based only on matching duration, codec, or a sparse contact-sheet spot-check.

To re-audit an existing output independently, run:

```bash
python3 scripts/verify_slideshow.py \
  --video /absolute/path/project/final-slideshow.mp4 \
  --manifest /absolute/path/project/slide-manifest.json \
  --images-dir /absolute/path/project/images \
  --expect-audio
```

## Analyze another reference

When the user supplies a new YouTube/video reference, route download and captions through `yt-dlp-superpowers`, visual evidence through `watch-video`, and scene changes through ffmpeg. Then run:

```bash
python3 scripts/analyze_reference.py \
  --vtt /absolute/path/captions.en-orig.vtt \
  --cuts /absolute/path/scene-cuts.txt \
  --duration SECONDS \
  --json-output /absolute/path/reference-analysis.json \
  --markdown-output /absolute/path/reference-analysis.md
```

Report both simple structural ratios and time-overlap ratios. Update calibration only when the new reference is intended to replace or extend this style.
