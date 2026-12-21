# Stickman Video Director — B2 Only

This fork is configured to offer one visual style:

## B2 · Colorful Hand-Drawn

Warm matte paper, irregular fine ink contours, muted watercolor-like colors, illustrated environments and props, simple readable stick figures, contextual reactions, meaningful prop/state progression, handwritten scene headings and compact ivory caption labels.

<video src="skills/directing-stickman-videos/assets/b2/public-showcases/b2-colorful-phone-weather.mp4" controls></video>

## Quick start

From `skills/directing-stickman-videos`:

```bash
npm ci
node scripts/autopilot.mjs doctor --style B2
node scripts/autopilot.mjs style-check --style B2 --ratio 16:9
node scripts/autopilot.mjs workflow --style B2 --ratio 16:9
node scripts/autopilot.mjs init /absolute/path/to/my-b2-project --style B2 --ratio 16:9
```

Use `--ratio 9:16` for a native portrait project. B2 is also the default when `init` is run without an explicit style. The CLI rejects non-B2 style selections and non-B2 existing projects.

## B2 production references

- [B2 visual production guide](skills/directing-stickman-videos/references/b2-colorful-handdrawn.md)
- [B2 approved style board](skills/directing-stickman-videos/assets/b2/approved-style-board.jpg)
- [B2 public showcase manifest](skills/directing-stickman-videos/assets/b2/public-showcase.json)
- [B2 colorful sleep sample](skills/directing-stickman-videos/assets/b2/public-showcases/b2-colorful-sleep.mp4)
- [B2 phone/weather sample](skills/directing-stickman-videos/assets/b2/public-showcases/b2-colorful-phone-weather.mp4)
- [B2 approved portrait sample](skills/directing-stickman-videos/assets/b2/portrait-approved-2026-11-13.mp4)

Read the [B2 installed workflow](skills/directing-stickman-videos/references/b-style-installed-workflow.md) for project setup, production, review and delivery.

## What remains intact

The restriction is on visual-style selection only. Shared story planning, project configuration, voiceover, word alignment, captions, animation/rendering, SFX, music, QA, export, delivery verification, utilities and dependencies are retained. No B2 references, sample videos or shared production files are removed.

Legacy style-specific implementation files and reference assets are intentionally preserved in the fork to avoid breaking shared dependencies. They are not exposed as choices by this B2-only entry point.
