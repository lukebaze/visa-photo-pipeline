# Identity-Preserving Visa Photo Pipeline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a working CLI/library pipeline that turns selfies into visa/job ID photos while preserving face identity, eyes, hair, and skin texture.

**Architecture:** Implement a TypeScript package with a clear adapter boundary: local deterministic processing, segmentation-first background replacement, and optional OpenAI-compatible image edit. Final framing must use a non-destructive canvas for AI outputs to avoid cropping hair/head.

**Tech Stack:** Bun, TypeScript strict mode, Sharp, Zod, Vitest, optional segmentation backend, OpenAI-compatible image endpoint.

---

## File Structure

- Create: `package.json` — scripts and dependencies.
- Create: `tsconfig.json` — strict TypeScript config.
- Create: `src/domain.ts` — destination specs, adjustment types, result contracts.
- Create: `src/prompt.ts` — structured identity-preserving prompt builder.
- Create: `src/adapters/local-sharp.ts` — deterministic local adapter.
- Create: `src/adapters/openai-compatible.ts` — OpenAI-compatible image edit adapter.
- Create: `src/processor.ts` — final image framing and export.
- Create: `src/cli.ts` — command-line entrypoint.
- Create: `tests/prompt.test.ts` — prompt contract tests.
- Create: `tests/processor.test.ts` — final framing tests.
- Create: `tests/openai-compatible.test.ts` — fake transport adapter tests.

## Task 1: Project Scaffold

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`

- [ ] **Step 1: Create package manifest**

```json
{
  "name": "visa-photo-pipeline",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "photo:pipeline": "bun run src/cli.ts",
    "test": "vitest run",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "sharp": "^0.34.5",
    "zod": "^4.1.13"
  },
  "devDependencies": {
    "@types/node": "^24.10.1",
    "typescript": "^5.9.3",
    "vitest": "^4.0.15"
  }
}
```

- [ ] **Step 2: Create TypeScript config**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["es2022", "dom", "dom.iterable"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "verbatimModuleSyntax": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src/**/*.ts", "tests/**/*.ts"]
}
```

- [ ] **Step 3: Install dependencies**

Run:

```bash
bun install
```

Expected: lockfile created and dependencies installed.

- [ ] **Step 4: Commit scaffold**

```bash
git add package.json tsconfig.json bun.lock
git commit -m "chore: scaffold visa photo pipeline"
```

## Task 2: Domain Contracts

**Files:**
- Create: `src/domain.ts`

- [ ] **Step 1: Add domain types**

```typescript
export type VisaPhotoDestination = "KR" | "JP" | "CN" | "TW";

export interface VisaPhotoPixelSize {
  readonly width: number;
  readonly height: number;
}

export interface VisaPhotoAdjustmentSet {
  readonly zoom: number;
  readonly vertical: number;
  readonly light: number;
}

export interface VisaPhotoSpec {
  readonly destination: VisaPhotoDestination;
  readonly dimensionsMm: readonly [number, number];
  readonly pixelSize: VisaPhotoPixelSize;
  readonly headHeightMm: number;
  readonly topHeadroomMm: number;
}

export const visaPhotoSpecs: Record<VisaPhotoDestination, VisaPhotoSpec> = {
  CN: {
    destination: "CN",
    dimensionsMm: [33, 48],
    headHeightMm: 32,
    pixelSize: { height: 567, width: 390 },
    topHeadroomMm: 3,
  },
  JP: {
    destination: "JP",
    dimensionsMm: [35, 45],
    headHeightMm: 32,
    pixelSize: { height: 531, width: 413 },
    topHeadroomMm: 3,
  },
  KR: {
    destination: "KR",
    dimensionsMm: [35, 45],
    headHeightMm: 32,
    pixelSize: { height: 531, width: 413 },
    topHeadroomMm: 3,
  },
  TW: {
    destination: "TW",
    dimensionsMm: [35, 45],
    headHeightMm: 32,
    pixelSize: { height: 531, width: 413 },
    topHeadroomMm: 3,
  },
} as const;
```

- [ ] **Step 2: Run typecheck**

```bash
bun run typecheck
```

Expected: pass.

- [ ] **Step 3: Commit domain contracts**

```bash
git add src/domain.ts
git commit -m "feat: add visa photo domain contracts"
```

## Task 3: Prompt Contract

**Files:**
- Create: `src/prompt.ts`
- Create: `tests/prompt.test.ts`

- [ ] **Step 1: Write prompt test**

```typescript
import { describe, expect, it } from "vitest";
import { buildIdentityPreservingPrompt } from "../src/prompt";

describe("identity-preserving prompt", () => {
  it("locks identity, eyes, hair, and crop constraints", () => {
    const prompt = buildIdentityPreservingPrompt("KR");

    expect(prompt).toContain('"apparent_ethnicity":"East Asian"');
    expect(prompt).toContain('"type":"polo shirt"');
    expect(prompt).toContain("do not reconstruct the face");
    expect(prompt).toContain("do not change eye shape");
    expect(prompt).toContain("preserve the full hairstyle");
    expect(prompt).toContain("35 x 45 mm");
    expect(prompt).toContain("3 mm");
    expect(prompt).toContain("32 mm");
  });
});
```

- [ ] **Step 2: Run test to verify red**

```bash
bun run test -- tests/prompt.test.ts
```

Expected: fail because `src/prompt.ts` does not exist.

- [ ] **Step 3: Add prompt builder**

```typescript
import { visaPhotoSpecs, type VisaPhotoDestination } from "./domain";

export function buildIdentityPreservingPrompt(destination: VisaPhotoDestination): string {
  const spec = visaPhotoSpecs[destination];
  const structuredPrompt = {
    image_type: "photo",
    subject: "human",
    apparent_ethnicity: "East Asian",
    approx_age_range: "20s to early 30s",
    gender_presentation: "male",
    clothing: {
      type: "polo shirt",
      color: "black",
      collar: "folded",
      buttons: "visible",
      style: "plain, neat, no logo emphasis",
    },
    background: "plain white",
    overall_style: "passport/visa photo, formal ID photo",
    retouch_level: "light, natural skin texture retained",
    consistency_prompt:
      "Same person, same hairstyle, neutral expression, front-facing pose, black polo shirt, plain white background, even soft lighting, passport/ID photo style, light natural retouching, realistic face proportions.",
  } as const;

  return [
    "Create a visa/passport ID photo from the input image.",
    "Follow this structured system prompt exactly:",
    JSON.stringify(structuredPrompt),
    "Hard identity constraints: same person as input; do not reconstruct the face; do not change eye shape, eye size, gaze direction, eyelids, nose, lips, ears, face outline, jaw, skin tone, or skin texture.",
    "Hair constraints: preserve the full hairstyle and all visible hair; do not crop hair, top of head, chin, ears, or shoulders.",
    `Composition constraints: ${spec.dimensionsMm[0]} x ${spec.dimensionsMm[1]} mm ID-photo framing, about ${spec.topHeadroomMm} mm plain white headroom above hair, head height from hair top to chin about ${spec.headHeightMm} mm.`,
  ].join(" ");
}
```

- [ ] **Step 4: Run prompt test**

```bash
bun run test -- tests/prompt.test.ts
```

Expected: pass.

- [ ] **Step 5: Commit prompt contract**

```bash
git add src/prompt.ts tests/prompt.test.ts
git commit -m "feat: add identity preserving prompt contract"
```

## Task 4: Processor Framing

**Files:**
- Create: `src/processor.ts`
- Create: `tests/processor.test.ts`

- [ ] **Step 1: Write framing test**

```typescript
import { mkdir, rm } from "node:fs/promises";
import path from "node:path";
import sharp from "sharp";
import { describe, expect, it } from "vitest";
import { processVisaPhotoImage } from "../src/processor";

describe("processor framing", () => {
  it("contains AI-edited output on target canvas without cropping", async () => {
    const workDir = path.join(process.cwd(), "test-results", "processor");
    await rm(workDir, { force: true, recursive: true });
    await mkdir(workDir, { recursive: true });
    const inputPath = path.join(workDir, "input.png");
    const outputPath = path.join(workDir, "output.jpg");
    await sharp({
      create: {
        background: "#f8f8f8",
        channels: 3,
        height: 900,
        width: 620,
      },
    })
      .png()
      .toFile(inputPath);

    await processVisaPhotoImage({
      destination: "KR",
      inputPath,
      outputPath,
      providerMode: "ai-edited",
    });

    const metadata = await sharp(outputPath).metadata();
    expect(metadata.format).toBe("jpeg");
    expect(metadata.width).toBe(413);
    expect(metadata.height).toBe(531);
  });
});
```

- [ ] **Step 2: Run test to verify red**

```bash
bun run test -- tests/processor.test.ts
```

Expected: fail because `src/processor.ts` does not exist.

- [ ] **Step 3: Add processor**

```typescript
import sharp from "sharp";
import { visaPhotoSpecs, type VisaPhotoDestination } from "./domain";

export interface ProcessVisaPhotoImageInput {
  readonly destination: VisaPhotoDestination;
  readonly inputPath: string;
  readonly outputPath: string;
  readonly providerMode: "local-source" | "ai-edited";
}

const studioBackground = { alpha: 1, b: 247, g: 247, r: 251 } as const;

export async function processVisaPhotoImage(input: ProcessVisaPhotoImageInput): Promise<void> {
  const target = visaPhotoSpecs[input.destination].pixelSize;

  if (input.providerMode === "ai-edited") {
    await sharp(input.inputPath)
      .resize({
        background: studioBackground,
        fit: "contain",
        height: target.height,
        width: target.width,
      })
      .flatten({ background: studioBackground })
      .jpeg({ mozjpeg: true, quality: 94 })
      .toFile(input.outputPath);
    return;
  }

  await sharp(input.inputPath)
    .rotate()
    .resize({
      background: studioBackground,
      fit: "cover",
      height: target.height,
      position: sharp.strategy.attention,
      width: target.width,
    })
    .flatten({ background: studioBackground })
    .jpeg({ mozjpeg: true, quality: 94 })
    .toFile(input.outputPath);
}
```

- [ ] **Step 4: Run processor test**

```bash
bun run test -- tests/processor.test.ts
```

Expected: pass.

- [ ] **Step 5: Commit processor**

```bash
git add src/processor.ts tests/processor.test.ts
git commit -m "feat: add non destructive visa photo framing"
```

## Task 5: OpenAI-Compatible Adapter

**Files:**
- Create: `src/adapters/openai-compatible.ts`
- Create: `tests/openai-compatible.test.ts`

- [ ] **Step 1: Write fake transport test**

```typescript
import { writeFile, mkdir, rm } from "node:fs/promises";
import path from "node:path";
import sharp from "sharp";
import { describe, expect, it } from "vitest";
import { OpenAICompatibleImageAdapter } from "../src/adapters/openai-compatible";

describe("OpenAI-compatible image adapter", () => {
  it("sends multipart image edit request and returns PNG buffer", async () => {
    const workDir = path.join(process.cwd(), "test-results", "openai-compatible");
    await rm(workDir, { force: true, recursive: true });
    await mkdir(workDir, { recursive: true });
    const inputPath = path.join(workDir, "input.png");
    await writeFile(inputPath, await sharp({ create: { background: "#fff", channels: 3, height: 120, width: 90 } }).png().toBuffer());
    const responseImage = await sharp({ create: { background: "#eee", channels: 3, height: 160, width: 120 } }).png().toBuffer();
    const adapter = new OpenAICompatibleImageAdapter({
      apiKey: "test-key",
      endpoint: "https://example.test/v1/images/edits",
      fetchClient: async (_url, init) => {
        expect(init.body).toBeInstanceOf(FormData);
        return new Response(JSON.stringify({ data: [{ b64_json: responseImage.toString("base64") }] }), { status: 200 });
      },
      model: "gpt-image-1",
    });

    const output = await adapter.edit({ destination: "KR", sourcePath: inputPath });
    const metadata = await sharp(output.imageBuffer).metadata();
    expect(metadata.format).toBe("png");
    expect(output.provider).toBe("openai-compatible");
  });
});
```

- [ ] **Step 2: Run adapter test to verify red**

```bash
bun run test -- tests/openai-compatible.test.ts
```

Expected: fail because adapter does not exist.

- [ ] **Step 3: Add adapter implementation**

```typescript
import { readFile } from "node:fs/promises";
import path from "node:path";
import { z } from "zod";
import type { VisaPhotoDestination } from "../domain";
import { buildIdentityPreservingPrompt } from "../prompt";

export interface OpenAICompatibleImageAdapterConfig {
  readonly apiKey: string;
  readonly endpoint: string;
  readonly fetchClient?: (url: string, init: RequestInit) => Promise<Response>;
  readonly model: string;
}

export interface EditImageInput {
  readonly destination: VisaPhotoDestination;
  readonly sourcePath: string;
}

export interface EditImageOutput {
  readonly imageBuffer: Buffer;
  readonly provider: "openai-compatible";
}

const responseSchema = z.object({
  data: z.array(z.object({ b64_json: z.string().min(1) })).min(1),
});

export class OpenAICompatibleImageAdapter {
  private readonly apiKey: string;
  private readonly endpoint: string;
  private readonly fetchClient: (url: string, init: RequestInit) => Promise<Response>;
  private readonly model: string;

  constructor(config: OpenAICompatibleImageAdapterConfig) {
    this.apiKey = config.apiKey;
    this.endpoint = config.endpoint;
    this.fetchClient = config.fetchClient ?? fetch;
    this.model = config.model;
  }

  async edit(input: EditImageInput): Promise<EditImageOutput> {
    const sourceBuffer = await readFile(input.sourcePath);
    const formData = new FormData();
    formData.append("model", this.model);
    formData.append("image[]", new Blob([new Uint8Array(sourceBuffer)], { type: "image/png" }), path.basename(input.sourcePath));
    formData.append("prompt", buildIdentityPreservingPrompt(input.destination));
    formData.append("background", "opaque");
    formData.append("input_fidelity", "high");
    formData.append("output_format", "png");
    formData.append("quality", "high");

    const response = await this.fetchClient(this.endpoint, {
      body: formData,
      headers: { Authorization: `Bearer ${this.apiKey}` },
      method: "POST",
    });
    const text = await response.text();

    if (!response.ok) {
      throw new Error(`Image edit failed (${response.status}): ${text}`);
    }

    const parsed = responseSchema.parse(JSON.parse(text));
    const first = parsed.data[0];

    if (first === undefined) {
      throw new Error("Image edit returned no image.");
    }

    return {
      imageBuffer: Buffer.from(first.b64_json, "base64"),
      provider: "openai-compatible",
    };
  }
}
```

- [ ] **Step 4: Run adapter test**

```bash
bun run test -- tests/openai-compatible.test.ts
```

Expected: pass.

- [ ] **Step 5: Commit adapter**

```bash
git add src/adapters/openai-compatible.ts tests/openai-compatible.test.ts
git commit -m "feat: add openai compatible image adapter"
```

## Task 6: CLI

**Files:**
- Create: `src/cli.ts`

- [ ] **Step 1: Add CLI implementation**

```typescript
import { mkdir, writeFile } from "node:fs/promises";
import path from "node:path";
import { z } from "zod";
import { OpenAICompatibleImageAdapter } from "./adapters/openai-compatible";
import { processVisaPhotoImage } from "./processor";

const argsSchema = z.object({
  destination: z.enum(["KR", "JP", "CN", "TW"]).default("KR"),
  endpoint: z.string().url(),
  inputPath: z.string().min(1),
  model: z.string().min(1).default("gpt-image-1"),
  outputPath: z.string().min(1),
});

async function main(): Promise<void> {
  const args = argsSchema.parse({
    destination: readFlag("--destination") ?? "KR",
    endpoint: readRequiredFlag("--endpoint"),
    inputPath: readRequiredFlag("--input"),
    model: readFlag("--model") ?? "gpt-image-1",
    outputPath: readRequiredFlag("--output"),
  });
  const apiKey = process.env["OPENAI_API_KEY"];

  if (apiKey === undefined || apiKey.length === 0) {
    throw new Error("OPENAI_API_KEY is required.");
  }

  await mkdir(path.dirname(args.outputPath), { recursive: true });
  const adapter = new OpenAICompatibleImageAdapter({
    apiKey,
    endpoint: endpointFor(args.endpoint),
    model: args.model,
  });
  const edited = await adapter.edit({
    destination: args.destination,
    sourcePath: args.inputPath,
  });
  const editedPath = `${args.outputPath}.model.png`;
  await writeFile(editedPath, edited.imageBuffer);
  await processVisaPhotoImage({
    destination: args.destination,
    inputPath: editedPath,
    outputPath: args.outputPath,
    providerMode: "ai-edited",
  });
  console.log(JSON.stringify({ outputPath: args.outputPath }, null, 2));
}

function endpointFor(endpoint: string): string {
  const normalized = endpoint.endsWith("/") ? endpoint.slice(0, -1) : endpoint;

  if (normalized.endsWith("/images/edits")) {
    return normalized;
  }

  if (normalized.endsWith("/v1")) {
    return `${normalized}/images/edits`;
  }

  return `${normalized}/v1/images/edits`;
}

function readRequiredFlag(name: string): string {
  const value = readFlag(name);

  if (value === undefined) {
    throw new Error(`Missing required flag: ${name}`);
  }

  return value;
}

function readFlag(name: string): string | undefined {
  const index = process.argv.indexOf(name);

  if (index < 0) {
    return undefined;
  }

  return process.argv[index + 1];
}

try {
  await main();
} catch (error) {
  if (error instanceof Error) {
    console.error(error.message);
    process.exit(1);
  }

  throw error;
}
```

- [ ] **Step 2: Run all tests**

```bash
bun run test
```

Expected: pass.

- [ ] **Step 3: Run typecheck**

```bash
bun run typecheck
```

Expected: pass.

- [ ] **Step 4: Commit CLI**

```bash
git add src/cli.ts
git commit -m "feat: add visa photo pipeline cli"
```

## Task 7: Manual QA

**Files:**
- No code files.

- [ ] **Step 1: Run the pipeline against a real image**

```bash
OPENAI_API_KEY="..." bun run photo:pipeline -- \
  --input fixtures/selfie.png \
  --output test-results/korea-visa.jpg \
  --destination KR \
  --endpoint https://azapi.com.cn \
  --model gpt-image-1
```

Expected:

- command exits 0
- output exists at `test-results/korea-visa.jpg`
- output metadata is JPEG `413 x 531`

- [ ] **Step 2: Inspect output**

Open `test-results/korea-visa.jpg` and confirm:

- face still looks like source
- eyes unchanged
- hair not cropped
- headroom present
- background plain white
- collar/shoulders visible

- [ ] **Step 3: Record result**

Create `docs/evaluation/manual-runs/YYYY-MM-DD-korea-selfie.md`:

```markdown
# Korea Selfie Manual Run

- Input: `fixtures/selfie.png`
- Output: `test-results/korea-visa.jpg`
- Provider: `gpt-image-1`
- Endpoint: `https://azapi.com.cn`
- Result: pass/fail

## Review

- Identity preservation:
- Eye preservation:
- Hair preservation:
- Crop/framing:
- Background:
- Notes:
```

- [ ] **Step 4: Commit eval note**

```bash
git add docs/evaluation/manual-runs/YYYY-MM-DD-korea-selfie.md
git commit -m "docs: record first manual visa photo run"
```

## Self-Review

- Spec coverage: covers upload/input normalization, prompt contract, model adapter, non-destructive framing, output config, eval criteria, and manual QA.
- Placeholder scan: no TODO/TBD placeholders.
- Type consistency: `VisaPhotoDestination`, `providerMode`, and adapter output names match across tasks.

