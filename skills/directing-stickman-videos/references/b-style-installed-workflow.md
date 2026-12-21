# B2 · Colorful Hand-Drawn — installed workflow

This fork exposes **B2 only**. Do not present or route to other visual styles.

## Check the installation and style

From the installed Skill directory:

```bash
node scripts/autopilot.mjs doctor --style B2
node scripts/autopilot.mjs style-check --style B2 --ratio 16:9
node scripts/autopilot.mjs workflow --style B2 --ratio 16:9
```

Use `9:16` for a native portrait project. The workflow command returns the current B2 production and acceptance references; it does not create a film or certify quality.

## Create a project

```bash
node scripts/autopilot.mjs init /absolute/project/path --style B2 --ratio 16:9
```

If `--style` is omitted during initialization, B2 is the default. New projects must be created outside the installed Skill directory.

## B2 production standards

Read [B2 Colorful Hand-Drawn](b2-colorful-handdrawn.md), [Autopilot](autopilot.md), [shared production QA](autopilot-production-qa.md), [sound system](autopilot-sound-system.md), [new-story transfer](b-story-transfer.md), [portability](b-portability.md), and [delivery completeness](b-delivery-completeness.md).

Use the approved B2 style board for new environment and prop artwork. Keep environments person-free; draw the stickman, props, pointers, labels and animated marks as separate layers with the B2 code motion kit. Use original story-specific staging rather than reusing the sample's plot or compositions.

Plan from the complete narration and actual word timings. Preserve continuous 1× voice, semantic ivory caption labels, restrained story-led SFX and suitable background music. Inspect actual encoded output with sound.

## Reference and acceptance

Compare landscape output with both portable B2 showcase films. For portrait, also compare the approved B2 portrait reference. Apply only the B2 checks in [the shared B1/B2/B3 reference-effect protocol](b1-b2-b3-reference-acceptance.md). Do not treat technical validation, a contact sheet or a written plan as visual acceptance. Keep unreviewed evidence pending and obtain the user's actual approval before authorized full production.

## Shared production infrastructure

The B2-only restriction changes the available visual-style choice, not the production engine. Preserve and continue using the existing shared project format, renderer, voice/audio pipeline, caption timing, sound mixing, QA, delivery verification, utilities and dependencies. Legacy style files and assets remain in the repository as preserved internal resources; they are not offered as selectable styles by this build.
