# Learning Goal 1

**Title:**
Build and Deploy an AI-Powered Prompt-to-PowerPoint Web App Using Next.js, Mantine UI, OpenAI, `pptx-svg`, and Cloudflare Workers

---

## 1. What will you achieve?

I will build and deploy a public web application on Cloudflare Workers where a user enters a text prompt (topic, audience, and desired slide count), an LLM accessed through the official `openai` TypeScript SDK generates structured multi-slide SVGs, the `pptx-svg` WebAssembly library converts those SVGs into a valid `.pptx` deck, and the user can preview each slide in the browser and download the `.pptx` file.

The application will be built with Next.js (App Router + TypeScript) and Mantine UI, and tested against 10 distinct test prompts across Microsoft PowerPoint, Google Slides, and LibreOffice Impress to verify that layouts, text, shapes, and colors survive SVG-to-PPTX conversion cleanly.

**I will be finished when:**
A live Next.js + Mantine UI application is deployed on a public URL where any user can enter a prompt, preview the OpenAI-generated SVG slides, and download a valid multi-slide `.pptx` file generated via `pptx-svg` that opens without repair warnings in PowerPoint and LibreOffice Impress.

---

## 2. Why do you want to achieve it?

Standard LLM chat interfaces generate slide outlines in plain text, leaving users to manually build every slide. I want to learn how to bridge generative AI output with a real, binary office file format in a production web stack—specifically combining structured LLM SVG generation with client-side WebAssembly (`pptx-svg`) rather than relying on heavy server-side Python scripts.

This goal directly supports my Term 2 Big Project direction by giving me hands-on experience building an end-to-end AI product feature—from prompt engineering and streaming/structured responses with the `openai` library to edge deployment on Cloudflare Workers and polished UI state management with Mantine. Beyond the minor, shipping a complete, publicly accessible full-stack AI tool (Next.js + TypeScript + Edge Workers + Wasm) will be a strong portfolio piece demonstrating that I can take an AI concept beyond a notebook into a usable application.

---

## 3. How will you achieve it?

1. **Scaffold the frontend and deployment pipeline:** Initialize a Next.js App Router project with TypeScript and Mantine UI (`@mantine/core`, `@mantine/hooks`, `@mantine/notifications`), configure the Cloudflare Workers adapter (`@opennextjs/cloudflare` + Wrangler), and deploy a working baseline page with environment secret handling.
2. **Master `pptx-svg` SVG-to-PPTX conversion:** Create a clean 16:9 starter `.pptx` template, inspect how `pptx-svg` outputs and parses `data-ooxml-*` attributes via `PptxRenderer` (`init()`, `loadPptx()`, `addSlide()`, `updateSlideFromSvg()`, `exportPptx()`), and build a working client-side TypeScript utility that converts an array of SVG strings into a downloadable `.pptx` `Blob`.
3. **Implement OpenAI SVG generation on the server:** Create a Next.js Route Handler running on Cloudflare Workers using the `openai` npm library with Structured Outputs (JSON schema returning slide titles and valid 16:9 SVG strings) and a strict system prompt defining allowed SVG primitives, `viewBox` dimensions, typography, and `pptx-svg`-compatible structure.
4. **Build the Mantine UI workflow:** Design and implement the prompt input form (topic, slide count selector, style preset), loading/progress feedback, interactive SVG slide carousel/preview, inline error alerts if an SVG fails validation, and a one-click `.pptx` download button.
5. **Validate, test with users, and harden edge cases:** Test 10 diverse prompts (pitch deck, technical overview, timeline, comparison table), open all 10 exported `.pptx` files in PowerPoint and LibreOffice Impress to fix clipping or unsupported SVG elements, and run short usability tests with 5 peers to refine the UI and prompt defaults.

---

## 4. Who or what do you need?

**People:**
- **Minor instructors:** Weekly architecture and code-review feedback on the Next.js API boundary, prompt design, and Cloudflare Workers configuration.
- **Five fellow minor students:** Real-world usability testers who will each generate a presentation from their own prompt and provide written feedback on generation speed, slide quality, and `.pptx` compatibility.

**Tools & software:**
- **Framework & UI:** Next.js (App Router, TypeScript), React, Mantine UI (`@mantine/core`, `@mantine/notifications`, `@tabler/icons-react`).
- **AI & Conversion:** Official `openai` Node/TypeScript SDK, `pptx-svg` npm package (WebAssembly GC + TypeScript wrapper).
- **Hosting & Tooling:** Cloudflare Workers account, Wrangler CLI, `@opennextjs/cloudflare`, GitHub for version control, and PowerPoint / LibreOffice Impress for verifying exported `.pptx` files.

**Data & resources:**
- OpenAI API key stored as a Cloudflare Workers encrypted secret (`OPENAI_API_KEY`).
- `pptx-svg` documentation, specifically its API reference and `docs/svg-specification.md` for round-trip SVG rules.
- A minimal 16:9 blank `.pptx` template file stored in `public/` to initialize `PptxRenderer.loadPptx()` before injecting generated SVGs per slide.
- Ten standardized test prompts covering varied slide layouts (title slide, bullet points, two-column layout, simple diagram) for repeatable regression testing.

**Possible obstacles, and what I will do about them:**
- **Obstacle 1: OpenAI generates invalid SVG or elements unsupported by `pptx-svg` (e.g., complex filters or missing `viewBox`).**
  *Mitigation:* Constrain the system prompt with concrete few-shot SVG examples inspected from `pptx-svg`'s own `renderSlideSvg()` output, validate SVG XML well-formedness and `updateSlideFromSvg()` return status (`"OK"` vs `"ERROR:..."`), and automatically run one repair/retry request if validation fails.
- **Obstacle 2: Cloudflare Workers request timeout or bundle size limits when handling LLM calls and Wasm.**
  *Mitigation:* Keep `pptx-svg` Wasm execution client-side in modern browsers (Chrome 119+, Firefox 120+, Safari 18.2+ with WebAssembly GC support) so Cloudflare Workers only handles lightweight Next.js SSR and the OpenAI API request, and stream or split multi-slide generation if a single request approaches Worker CPU/wall-clock limits.
- **Obstacle 3: OpenAI API costs or rate limits during testing.**
  *Mitigation:* Use a fast, cost-efficient model (such as `gpt-4o-mini` or `gpt-5-mini`) during development, set a hard monthly spend cap on the OpenAI dashboard, and cache mock SVG responses locally for UI layout work.

---

## 5. Timeline

**Start date:** 2026-11-29

**Target completion date:** 2027-02-02

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Next.js + Mantine UI app deployed to Cloudflare Workers; static test SVG converts cleanly to a downloadable `.pptx` via `pptx-svg`. | 2026-12-11 |
| 2 | End-to-end MVP working: prompt sent to OpenAI SDK returns multi-slide SVGs, previews in Mantine UI, and exports as a multi-slide `.pptx`. | 2027-01-08 |
| 3 | All 10 test prompts pass PowerPoint/LibreOffice verification and 5-peer usability feedback fixes are implemented. | 2027-01-25 |
| 4 | Final bug fixes, README/architecture docs, reflection, and live Cloudflare Workers demo complete for portfolio review. | 2027-02-02 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 1 - AI PowerPoint Generator Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Explore and Setup
    Set up Next.js, Mantine UI, and Cloudflare Workers :a1, 2026-11-29, 5d
    Prototype pptx-svg SVG-to-PPTX export pipeline     :a2, after a1, 7d
    Baseline converter live on Workers                 :milestone, m1, 2026-12-11, 0d

    section Build Core Pipeline
    Build OpenAI API route and SVG prompt schema       :b1, 2026-12-11, 14d
    Connect Mantine prompt UI, preview, and PPTX export:b2, after b1, 14d
    End-to-end MVP complete                            :milestone, m2, 2027-01-08, 0d

    section Test and Refine
    Verify 10 decks in PowerPoint and run 5 user tests :c1, 2027-01-08, 10d
    Fix SVG-to-PPTX edge cases and polish Mantine UI   :c2, after c1, 7d
    Tested and verified release                        :milestone, m3, 2027-01-25, 0d

    section Buffer and Finalize
    Buffer for bug fixes and Workers edge-case check   :d1, 2027-01-25, 5d
    Write documentation and portfolio reflection       :d2, after d1, 3d
    Final app and portfolio evidence ready             :milestone, m4, 2027-02-02, 0d
```

---

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 2026-11-22 | Defined the learning goal scope, reviewed the `pptx-svg` API (`PptxRenderer`, `updateSlideFromSvg`, `exportPptx`), and planned the timeline from Nov 29 to Feb 2. | Plan complete; ready to initialize the Next.js, Mantine UI, and Cloudflare Workers project on 2026-11-29. |