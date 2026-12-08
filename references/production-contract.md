# Production Contract

Use this reference when creating deliverables, selecting a model, generating images, or rendering the timed slideshow.

## Project folder

Create one task-specific folder with this structure:

```text
project-name/
├── source-script.txt
├── art-direction-selection.json
├── slide-manifest.json
├── slide-manifest.md
├── style-anchor.png
├── prompts/
│   ├── slide-0001.txt
│   └── ...
├── images/
│   ├── slide-0001.png
│   └── ...
├── qa-report.md
├── storyboard-approval.json  # only after explicit post-review approval
├── timeline.ffconcat
├── final-slideshow.frame-allocation.json
├── final-slideshow.verification.json
└── final-slideshow.mp4        # only when rendering is requested
```

Keep slide numbers zero-padded and stable. Never renumber approved slides silently; insert a suffix or regenerate the manifest when timing changes.

## Required manifest fields

Every `slide-manifest.json` slide must contain:

- `slide`
- `image_file`
- `start_seconds`
- `end_seconds`
- `duration_seconds`
- `voiceover_reads_on_this_image`
- `word_count`
- `sentence_ids`
- `narrative_function`
- `visual_concept`
- `layout`
- `primary_expression`
- `continuity_notes`
- `on_image_text`
- `image_prompt`
- `negative_prompt`
- `generation_model`
- `generation_route`
- `status`

The top-level `project` object must contain `art_direction_profile` with exactly `simple-cute` or `full-color-expressive`. Record the explicit user choice and public comparison URL in `art-direction-selection.json`. Do not generate images while either record is missing or inconsistent.

The readable Markdown plan must use the exact column heading **Voiceover reads on this image**.

## Art-direction enrichment

After `scripts/plan_slides.py` creates timing beats, fill every placeholder before generation:

1. `narrative_function`: setup, action, danger, contrast, list, sequence, mechanism, evidence, number, objection, question, humor, payoff, or bridge.
2. `visual_concept`: one visible claim stated in concrete language.
3. `layout`: select one layout from the style bible.
4. `primary_expression`: select one expression and pose from the expression library.
5. `continuity_notes`: name the recurring character/location/prop anchors that must remain unchanged.
6. `on_image_text`: list exact short labels. Use an empty list when no text is required.
7. `image_prompt`: write a complete prompt using the style-bible skeleton.

Do not allow `TBD`, `null`, or vague concepts such as “show what the narration says” in a generation-ready manifest.

## Default image route: Google Nano Banana 3 via GenMedia

Use **Google Nano Banana 3** through the local GenMedia CLI by default:

- **Text-to-image:** `google/nano-banana-3`
- **Style-anchor / reference-conditioned edit:** `google/nano-banana-3/edit` (`image_urls` accepts the approved style anchor and routed atlas frames)
- **Recommended flags:** `--aspect_ratio 16:9 --resolution 1K --output_format png --num_images 1` (keep `limit_generations` set to `true`; `2K`/`4K`/`8K` are supported when needed).
- **Measured costs (Dec 8, 2026 on Fal):** `1K` text-to-image ~$0.045–$0.051, `2K` ~$0.070, `1K` edit ~$0.048 (`4K`/`8K` cost more).

- Generate the project style anchor first and reuse it via `google/nano-banana-3/edit` for every conditioned slide.
- Save every selected image into the project `images/` folder under its manifest filename.
- If GenMedia is unavailable, stop and report the blocker rather than silently switching to another model.
- Legacy manifests or flags referencing retired Nano Banana 2 / Nano Banana 2.1 IDs transparently map to `nano-banana-3` (`google/nano-banana-3` / `google/nano-banana-3/edit`).

Set manifest values to:

```json
{
  "generation_model": "nano-banana-3",
  "generation_route": "genmedia-nano-banana-3"
}
```

## Optional alternate models

Resolve model aliases with `genmedia models` before a paid run because endpoint names can change. Nano Banana 2 and Nano Banana 2.1 are retired; the following alternate routes remain selectable when explicitly requested:

| User-facing alternate | Route / GenMedia fal endpoint |
|---|---|
| GPT Image 2 (Codex built-in) | `codex-built-in-image-gen` (`image_gen`) |
| GPT Image 2 (Fal / GenMedia) | `openai/gpt-image-2` / `openai/gpt-image-2/edit` |
| GPT Image 1 | `fal-ai/gpt-image-1/text-to-image` |
| Nano Banana Pro | `fal-ai/nano-banana-pro` |
| SeedDream 5.0 Pro | `bytedance/seedream/v5/pro/text-to-image` |
| FLUX (e.g. FLUX 2 Pro) | `fal-ai/flux-2-pro` |

Use this table only when the user selects an alternate provider/model. Keep one model for an entire project when consistency matters.

Prefer Google Nano Banana 3 by default; consider GPT Image 2, Nano Banana Pro, or SeedDream 5.0 only if the user explicitly requests them for a specific typography-heavy or stylistic need. Mixing models can create style drift, so use a different model only for a failed slide or with user approval.

Before an unfamiliar endpoint, run:

```bash
genmedia schema ENDPOINT_ID
genmedia run --help
```

Never expose the GenMedia configuration or API key.

## Consistency workflow

1. Confirm the explicit `simple-cute` or `full-color-expressive` selection and load only that profile's reference pack.
2. Generate a project style anchor containing the protagonist, supporting roles, animals, recurring props, palette, line examples, and the 3×3 expression grid.
3. Generate three proof slides:
   - one single narrative scene;
   - one 2×2 grid;
   - one text-light diagram or timeline.
4. Obtain approval before generating a large paid batch.
5. Use the approved style anchor as a reference input whenever the endpoint supports it.
6. Keep the same model, profile, aspect ratio, style block, character description, and reference inputs across the batch.
7. Generate in small batches and run QA before continuing.

## QA per image

Check and record:

- file exists and is 16:9;
- voiceover concept is immediately recognizable;
- required characters and props are present;
- expression matches the manifest;
- character continuity matches the style anchor;
- grid cell count and reading order are correct;
- exact labels are spelled correctly;
- no extra text, logos, signatures, or watermarks;
- no realistic, painterly, glossy, or 3D style drift;
- safe margins are respected.

Retry only failed slides. Preserve approved images and their slide numbers.

## Timing modes

### Script only

Run `scripts/plan_slides.py`. It estimates at the calibrated reference rate and partitions narration at sentence/clause boundaries.

### Target duration

Pass `--duration SECONDS`. Keep the same concept cadence but scale timestamps to the requested duration.

### Final voiceover audio

Transcribe or align the final audio to word-level timestamps first. Pass a JSON word list to `--timed-words`; every entry must contain `start` and `end`, and its word count must match the tokenized script. Treat audio timings as authoritative.

### Rendering

Rendering has a mandatory post-storyboard approval gate:

1. Complete and QA all slides.
2. Present a timed review deck containing every numbered slide and its exact **Voiceover reads on this image** span.
3. Stop and ask the user for changes or the exact approval phrase: **I approve this storyboard for video rendering.**
4. Revise and re-present when changes are requested.
5. Only after explicit approval of the latest storyboard, run `scripts/approve_storyboard.py --confirm-user-approved` to bind the approval to the current manifest hash.
6. Run `scripts/render_slideshow.py` with the manifest, images folder, and optional final audio.
7. Require its automatic CFR, frame-count, keyframe, source-image, and full-decode verification to pass before delivering the MP4.

The renderer refuses to create video without a valid approval receipt. Any manifest change invalidates the receipt and requires another user review. `--check-only` may run before approval because it validates inputs without rendering.

### Frame-accurate render contract

Never render the final slideshow by feeding still-image durations directly into one variable-frame-rate concat encode. That approach can preserve the container duration while omitting frames, holding some slides too long, and skipping other approved slides.

Use the bundled renderer's fail-closed sequence:

1. Convert every approved slide interval to an explicit integer frame range at the requested FPS.
2. Encode each slide as an independent constant-frame-rate H.264 segment beginning with a keyframe.
3. Verify every segment's frame count before concatenation.
4. Concatenate segments without re-timing, then mux the final audio.
5. Require the final video to contain exactly `floor(manifest duration × FPS)` decoded video frames.
6. Require strict `30/1` average and nominal frame rate by default.
7. Decode and compare the start, midpoint, and end frame of every slide interval against its source image.
8. Require one slide-start keyframe per manifest slide and a clean full video/audio decode.
9. Save the machine-readable evidence in `final-slideshow.verification.json`.

Any failed invariant blocks delivery and must leave the prior verified output untouched.

## Completion definition

Do not call a project complete until:

- every voiceover word belongs to a slide;
- no slide has missing timing, concept, expression, prompt, or image;
- image count and duration are reconciled;
- the first and final frames are intentional;
- all labels pass proofreading;
- the latest timed storyboard was presented and explicitly approved by the user;
- `storyboard-approval.json` matches the exact current manifest;
- the rendered timeline, when requested, matches the final voiceover duration;
- the final video frame count equals `floor(manifest duration × FPS)`;
- the verification report proves every manifest slide at its start, midpoint, and end with zero failures.
