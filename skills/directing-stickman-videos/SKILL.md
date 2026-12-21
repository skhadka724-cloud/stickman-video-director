---
name: directing-stickman-videos
description: "Create finished 2D stickman explainer videos using one visual style only: B2 Colorful Hand-Drawn. Includes story planning, reference-guided artwork, native scene animation, voiceover, semantic captions, sound design, rendering and delivery."
---

# Stickman Video Director — B2 only

**The only available visual style is B2 · Colorful Hand-Drawn.** Do not offer, select, generate, or route projects to any A-series or other B-series style. New projects default to B2. If an old project uses another style, explain that it is not supported by this B2-only build and start a new B2 project; do not silently convert its artwork.

## B2 visual contract

Read [B2 Colorful Hand-Drawn](references/b2-colorful-handdrawn.md) before authoring. Use warm matte paper, irregular fine ink, muted but varied watercolor-like colors, recognizable illustrated environments and props, simple readable figures, contextual small reactions, meaningful prop/state progression, handwritten scene headings and compact ivory caption labels. Keep the B2 character/background split and use the approved B2 board as the image reference for new environments and props.

The B2 style is inspired by the visual language documented in the B2 profile. Inspiration is not permission to copy another creator's exact scenes, scripts, characters, compositions or audio. Create original story-specific staging.

## Required production route

1. Read [Autopilot](references/autopilot.md), [B2 visual direction](references/b2-colorful-handdrawn.md), [shared production QA](references/autopilot-production-qa.md), [sound system](references/autopilot-sound-system.md), [new-story transfer](references/b-story-transfer.md), and [portability checks](references/b-portability.md).
2. Confirm the script, audience, language, requested duration and native aspect ratio (16:9 or 9:16). Preserve the user's approved wording and accepted audio.
3. Run `node scripts/autopilot.mjs doctor --style B2` and `node scripts/autopilot.mjs style-check --style B2 --ratio 16:9` (or `9:16`). Inspect the actual B2 references and returned guidance.
4. Run `node scripts/autopilot.mjs workflow --style B2 --ratio 16:9` (or `9:16`). Initialize a fresh external project with `node scripts/autopilot.mjs init /absolute/project/path --style B2 --ratio 16:9`.
5. Author the complete story-specific scenes, separate background/character/prop layers, actual action and contact, narration-aligned semantic captions, SFX and music. Use continuous 1× narration and actual word timings. Do not use placeholder slides, repeated layouts, camera drift or generic motion as a substitute for meaningful picture progression.
6. Render a representative preview, inspect the actual encoded picture and sound against the B2 landscape samples and, for portrait, the approved B2 portrait sample. Repair actual problems before continuing.
7. Follow the B2 reference-effect acceptance protocol in [B1/B2/B3 reference acceptance](references/b1-b2-b3-reference-acceptance.md), applying **only its B2 criteria**. Keep unknown or unreviewed checks pending. User approval and production authorization remain separate from technical checks.
8. Render the authorized full film, inspect the complete encode, and run [delivery completeness](references/b-delivery-completeness.md). Deliver the MP4 and project/checkpoint with truthful review status.

## B2 references to preserve and use

- [B2 approved style board](assets/b2/approved-style-board.jpg) and provenance JSON.
- [B2 public showcase manifest](assets/b2/public-showcase.json).
- [B2 colorful sleep showcase](assets/b2/public-showcases/b2-colorful-sleep.mp4).
- [B2 phone/weather showcase](assets/b2/public-showcases/b2-colorful-phone-weather.mp4).
- [B2 approved native portrait sample](assets/b2/portrait-approved-2026-11-13.mp4) and its scope manifest.
- [B2 drawing and motion helpers](scripts/b-code-motion-kit.mjs).

## Shared systems remain available

Keep the existing installation, project configuration, script/story planning, voice selection, audio alignment, caption timing, SFX/music mixing, rendering/export, QA, delivery verification, file utilities and dependencies. These are shared production infrastructure, not extra visual styles. Do not delete shared files or assets merely because they also supported another style.

## Style restriction

The primary entry point accepts only `B2`. Any explicit non-B2 style selection must fail with a clear message. An omitted style on project initialization resolves to B2. Do not expose other style galleries or ask the user to choose among styles.
