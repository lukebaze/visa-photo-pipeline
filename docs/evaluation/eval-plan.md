# Visa Photo Pipeline Evaluation Plan

## Purpose

Evaluate whether the generated photo is both compliant and identity-preserving.

## Eval Dataset

Start with at least 30 source photos:

- 10 office/selfie backgrounds
- 10 low-light indoor photos
- 5 HEIC iPhone photos
- 5 difficult hair/edge cases

For every source image, store:

- original input
- normalized PNG
- generated output
- provider/model used
- prompt version
- validation metrics
- human review notes

## Automated Checks

### File Checks

- Output exists.
- Output format is JPEG.
- Output dimensions match destination:
  - Korea/Japan/Taiwan: `413 x 531`
  - China: `390 x 567`
- Color space is sRGB.

### Framing Checks

Use face/landmark detector to estimate:

- eyes visible
- mouth closed
- top of hair not clipped
- chin not clipped
- face centered
- head height within configured band
- top headroom within configured band
- shoulders/collar visible

### Identity Checks

Use a face embedding model or human review gate:

- Same person score passes threshold.
- Eye shape unchanged.
- Nose/lips/face outline not visibly changed.
- Skin tone not whitened.
- Skin texture still natural.

Automated identity checks should never be the only gate. At least one human spot-check is required before accepting a new model/provider.

## Manual Review Rubric

Score each output from 1 to 5:

- Identity preservation
- Eye preservation
- Hair preservation
- Skin naturalness
- Background cleanliness
- Visa framing
- Overall realism

Passing threshold:

- Identity preservation: at least 4
- Eye preservation: at least 4
- Hair preservation: at least 4
- Visa framing: at least 4
- No category below 3

## Regression Tests

Every model/prompt change must compare against the prior accepted output:

- If identity is worse, reject.
- If hair/head is cropped, reject.
- If output becomes too polished or "AI beauty", reject.
- If framing improves but eyes change, reject.

## Provider Acceptance Rule

A provider/model is production-eligible only if it passes:

- 30-photo eval set
- no severe identity failures
- no repeated head-crop failures
- stable latency under operational threshold
- predictable error handling

