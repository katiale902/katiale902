# Shared AI image production workflow

Source: [CompVis latent-diffusion](https://github.com/CompVis/latent-diffusion) (2022 research implementation). Reviewed README, MIT source license and environment.yaml (Python 3.8.5, PyTorch 1.7, CUDA 11, text-to-image checkpoint approximately 5.7 GB). Use its architectural concepts, not its legacy runtime, scripts or model weights. Source code license does not resolve weight, dataset or generated asset rights.

## Manual provider-neutral workflow

- Choose mode: text-to-image for new artwork; reference-guided generation for continuity; inpainting for a selected part of an authorized image. Define subject, original composition, light, brand constraints, exclusions and target export dimensions. Keep actual artwork separate from prompts and never include private customer, health or contributor details.
- For reference edits identify the approved source asset and record authorization. Specify a mask in source-image coordinates, desired changes inside it and preserve instructions outside it. A mask specification is not an actual rendered image; reject outputs that alter protected brand marks, people or factual details.
- Plan a small variation count and optional seed. The adapter may map these hints to model-specific seeds, conditioning/guidance, sampling steps and supported native dimensions. Seeds do not guarantee repeatability across engines/versions and do not guarantee identity consistency. Record the chosen tool, model/version, actual settings, input rights and output provenance when material is produced.
- Generate or edit only with a separately approved, rights-reviewed provider on synthetic or authorized material. Review composition, continuity, resolution, captions, factual claims, accessibility, rights and mask preservation before export or publication. Keep originals intact and preserve approved company assets.
- Prefer a manual export/import boundary first. A future runtime adapter must use explicit per-job permission, cost and time bounds, allowlisted local endpoints or approved providers, credential isolation, safe model loading, no arbitrary script execution, redaction, cancellation, and human review. Do not install legacy packages, download unverified checkpoints, send private material, change agent configuration, add Actions, or enable automatic publishing.

## Application presets
| Project | Use | Guardrail |
|---|---|---|
| Funky Cat Haus | Art-house campaign, packaging background, storyboard frame and thumbnail | Preserve master logo and approved packaging; never reveal or invent box contents. |
| Lisbon Dreaming | Editorial illustration, visual diaries and conceptual shot references | Keep approved identity; identify illustrations; do not pass generated scenes off as documentary events. |
| YouTube/creative production | Shot continuity, thumbnail composition and frame reference | Original or licensed assets only; no implied video generation from an image model. |
| Eating Kat | Optional illustration concepts | Keep approved tuxedo-cat master logo intact; no personal or meal/symptom records. |
| Maria's author site | Approved book promo concepts | Preserve locked brand; no manuscript, private photos or fabricated endorsements. |
| GhostOffice | Manual creative task briefs | No automatic calls, upload, publishing or credentials. |

Future candidates to investigate (not installed or verified here): [Diffusers](https://github.com/huggingface/diffusers), [ComfyUI](https://github.com/Comfy-Org/ComfyUI), [Draw Things community](https://github.com/drawthingsai/draw-things-community). Assess exact releases, hardware, weights and code rights, side effects and costs before any pilot. Do not assume all tools run on every Mac or are free to host.
