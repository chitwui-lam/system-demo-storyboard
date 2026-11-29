# System Demo Storyboard (Public Template)

A lightweight planning pack for short product demo videos: blank templates plus one fictional example. No screenshots, no client names, no secrets, no video binaries.

## Problem

Product demos often fail because the shoot starts before the story is locked: unclear audience, overclaimed features, missing proof points, and a weak call-to-action. Reworking footage is expensive; rewriting a shot list is cheap.

## Approach

Use two markdown templates before you open a camera or screen recorder:

1. **Demo outline** — audience, proof points, explicit do-not-claim list, CTA.
2. **Storyboard / shot list** — shot number, visual, voiceover (VO), on-screen text, duration.

Fill the outline first, then expand into the shot list. Keep total runtime tight (≈90–150 seconds for a walkthrough).

## How to use

```bash
cd system-demo-storyboard
mkdir -p demos
cp templates/demo-outline.md demos/my-product-outline.md   # or edit in place
cp templates/storyboard.md demos/my-product-storyboard.md
```

1. Complete `demo-outline.md` sections (audience → proof points → do-not-claim → CTA).
2. Expand into `storyboard.md` rows; aim for one idea per shot.
3. Optional: read `examples/sample-storyboard.md` for a fictional ~2 min beat sheet ("Acme Ops Calendar").
4. Record only after durations sum to your target length.

## Contents

| Path | Purpose |
|------|---------|
| `templates/demo-outline.md` | Blank planning outline |
| `templates/storyboard.md` | Blank shot-list table |
| `examples/sample-storyboard.md` | Fictional Acme Ops Calendar demo |
| `demos/` | Working copies of filled-in templates (no client media) |

## What this is / is not

| Is | Is not |
|----|--------|
| Public planning template | Client deliverable or NDA material |
| Fictional example product | Real customer names or logos |
| Markdown-only | Screenshots or video files |

## License

MIT © 2026 Ray Lam
