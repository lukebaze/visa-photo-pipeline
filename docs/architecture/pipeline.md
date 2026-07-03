# Identity-Preserving Visa Photo Pipeline

## Goal

Convert a selfie into a compliant visa/job ID photo while preserving identity. The pipeline must avoid the failure mode where a generative model makes the image look polished but changes the user's eyes, face shape, skin tone, or hair.

## Target Output

For Korea-style 35 x 45 mm framing:

- Output pixel size: `413 x 531`.
- Background: plain white or off-white.
- Head is centered and front-facing.
- Full hair and chin are visible.
- Approximately 3 mm of plain background above the top of the hair.
- Head height from hair top to chin is approximately 32 mm within a 45 mm photo height.
- Neck, collar, and upper shoulders remain visible.

## Pipeline Stages

### 1. Input Normalization

Responsibilities:

- Accept `jpg`, `jpeg`, `png`, `webp`, and `heic`.
- Convert HEIC to PNG before pixel processing when the runtime cannot decode HEIC directly.
- Auto-orient from EXIF.
- Preserve the source image separately for audit and retry.

### 2. Face and Body Analysis

Responsibilities:

- Detect face bounding box.
- Detect eye centers, chin, hair/top-of-head approximation, and shoulders.
- Estimate whether the source is usable:
  - face visible
  - both eyes visible
  - no extreme head turn
  - enough resolution
  - no heavy blur

### 3. Identity-Preserving Edit

Preferred production mode:

- Segment person from background.
- Keep original face pixels for the face/eye/nose/lip region.
- Replace or clean background.
- Optionally normalize clothing/posture only below the neck if the product requires it.

Fallback generative mode:

- Use image-edit model with strict identity prompt.
- Never use aggressive beautification.
- Never use final destructive crop on model output.

### 4. Final Framing

Important implementation rule:

- For AI-edited output, use `contain` on the target canvas to avoid cropping hair/head.
- For raw local crop from a wide selfie, `cover` may be used only when the crop is driven by detected face landmarks.

Final export:

- JPEG.
- `413 x 531` for Korea/Japan/Taiwan-style 35 x 45 mm.
- `390 x 567` for China-style 33 x 48 mm.
- sRGB.
- Quality target: 90-95.

### 5. Validation Gate

Reject or require retry if:

- hair/top of head is clipped
- chin is clipped
- eyes changed visibly
- face shape changed visibly
- skin is whitened or over-smoothed
- output is too zoomed in
- output is too small in frame
- background is not plain
- shoulders/collar are missing

## Adapter Strategy

### Local Adapter

Purpose:

- Deterministic crop/light/export.
- Useful for development and fallback.
- Does not perform real background replacement unless segmentation is added.

### Segmentation Adapter

Purpose:

- Keep source face pixels.
- Replace background non-generatively.
- Best path for identity preservation.

Recommended engines:

- MediaPipe Selfie Segmentation for fast local prototype.
- SAM/SAM2 or RMBG-style model for higher-quality cutout.

### OpenAI-Compatible Image Adapter

Purpose:

- Background cleanup and studio conversion through providers such as OpenAI or compatible relays.

Risk:

- Can reconstruct face and eyes.

Required mitigations:

- Strong identity prompt.
- Low-edit wording.
- Post-generation identity eval.
- Final `contain` canvas, not `cover` crop.

## Known Failure Modes From Prototype

- Prompt alone did not prevent eye/face changes.
- Final `cover` crop caused top-of-hair clipping when the model already returned a tight portrait.
- "Beautify" style appeared even when not requested.
- Generative model followed framing better than identity.

## Product Decision

The production pipeline should be segmentation-first and generative-second. Generative editing is acceptable for a preview, but the user-facing "trusted" result should preserve original face pixels or pass identity eval.

