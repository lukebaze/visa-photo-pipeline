# Visa Photo Pipeline

Identity-preserving pipeline for turning a selfie into a visa/job ID photo.

The key constraint is not just "make it look like a visa photo". The output must keep the person's real face structure, eyes, skin tone, skin texture, hair, expression, and overall identity as close to the source image as possible.

## Documents

- [Pipeline architecture](docs/architecture/pipeline.md)
- [Identity-preserving prompt contract](docs/prompts/identity-preserving-system-prompt.json)
- [Evaluation plan](docs/evaluation/eval-plan.md)
- [Implementation plan](docs/superpowers/plans/2026-07-03-identity-preserving-visa-photo-pipeline.md)

## Product Principle

Use generative image editing only where it is useful: background cleanup, posture normalization, and studio-photo conversion. Do not trust it to preserve face identity by default.

The production path should prefer:

1. Detect and normalize input orientation.
2. Preserve original face pixels whenever possible.
3. Replace/clean background without reconstructing the face.
4. Frame into the destination visa ratio with canvas/contain, not destructive crop.
5. Run objective and human eval before accepting output.

