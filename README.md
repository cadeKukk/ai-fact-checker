# AI Fact Checker

Verified information platform teaching what's truly happening under the hood of modern AI. It fact-checks models, providers, and capabilities across the industry against 204 cited sources.

**Live site:** https://web-tau-peach-63.vercel.app

Built by [Cade Kukk](https://cadekukk.vercel.app/) in collaboration with Dr. Blackwood and Professor Dolence at Longwood University.

![AI Fact Checker's Learn page: the AI Fundamentals course with a Start the course button and the first seven of nine lessons, beside the sidebar with Learn, Companies, Fact Check, Compare and Sources](docs/screenshot-home.png)

<sub>Screenshots taken on November 11, 2026 from a local production build of `web/` (v0.8.0, data updated Aug 30, 2026).</sub>

## What's in this repo

| Path | Description |
|------|-------------|
| `web/` | The web application — Next.js (App Router), deployed to Vercel. This is the live, actively developed version. |
| `AI Fact Checker/` | Rebuilt native SwiftUI iPhone/iPad app matching the web experience, with offline content and illustrations. See [iOS setup and release notes](docs/ios/README.md). |

## The web app

The front door is **Learn** — a 9-lesson animated mini-course (AI Fundamentals) that opens with an interactive walkthrough of the app itself: practice tapping highlighted terms (and chaining through definitions), explore a live map of the app's five sections, and try a working mini version of the global search. The rest of the course covers neural networks, language models, tokens, parameters, and how to spot AI misinformation. Course progress is saved locally, so returning visitors pick up where they left off.

Finishing AI Fundamentals unlocks **AI in Depth** (`/learn/advanced`) — a 7-lesson advanced course on transformer architecture, the training pipeline, reasoning and test-time compute, agents and MCP, benchmark literacy, AI security (jailbreaks vs. prompt injection), and the open-weight ecosystem. Every lesson is built around an interactive widget: run a forward pass through a 3D transformer layer stack, tap words in an attention playground, route tokens through a Mixture-of-Experts, compare the same prompt across training stages, turn a thinking-budget dial, watch an agent loop run, un-truncate a misleading launch chart, execute (and then block) a prompt-injection attack, and quantize a 70B model until it fits on a laptop.

![AI in Depth, lesson 1 "Inside the Transformer": the seven advanced lessons in a sidebar, the lesson text with its cited source, and a 3D layer-stack widget with a Run button](docs/screenshot-advanced.png)

After the course, **Knowledge Check** (`/learn/practice`) tests what stuck: a 10-question quiz on AI terminology in which every concept is illustrated by a hand-built animated visual. Questions alternate between "which term describes this concept?" and "what does this term refer to?", and each answer is followed by an explanation with the term's definition and a concrete example. 46 terms are in rotation — from foundations like neural networks, nodes, weights, and backpropagation up to current topics like MCP and data contamination — each with its own looping SVG scene; score, accuracy, streaks, and lifetime stats persist locally.

![Knowledge Check, question 1 of 10: an animated backpropagation diagram with four answer choices](docs/screenshot-practice.png)

Behind it, four reference sections backed by a hand-curated, source-cited dataset:

- **Companies** (`/companies`) — 23 organizations and 85 systems, filterable by category. Beyond frontier LLMs, the catalog covers image/video/audio generators, scientific and perception models, AI products, **agent harnesses** (Cursor, Claude Code, Codex, Aider, Cline, OpenHands — the software around a model that gives it tools and a loop), and **local runtimes** (LM Studio, Ollama, llama.cpp — the stack that actually loads a GGUF on your machine). Each company page also has an **Earlier Models** timeline of landmark historical systems. Non-language systems carry a category badge, and token-based comparisons in Compare stay LLM-only.
- **Fact Check** (`/fact-check`) — 62 verified answers to common AI questions — from "Can AI think?" to harnesses vs models, LM Studio vs Ollama vs llama.cpp, energy use, copyright, and political bias — each tagged with a confidence level that reflects the strength of available evidence.
- **Compare** (`/compare`) — side-by-side model comparison across quality, speed, context, value, and versatility, with transparent scoring.
- **Sources** (`/sources`) — 204 sources behind every claim, filterable by type: official documentation, peer-reviewed and arXiv research papers (from the Transformer paper to alignment-faking and test-time-compute research), GitHub repositories, and news coverage. Most Fact Check answers now cite the academic literature directly.

A **⌘K search palette** covers everything — companies, models, fact-checked questions, and the full 86-term AI glossary, which opens in place from anywhere in the app. Terms are also inline-highlighted throughout.

Every page is a real URL, so lessons, model pages, comparisons, and searches are all shareable:

```text
/learn?lesson=3
/companies/moonshot/kimik3
/compare?models=kimik3,gpt56sol,claudeopus5
/fact-check?q=Can%20AI%20think%3F
```

![The Companies directory: category filters, counts of 23 companies, 85 models and 204 sources, and cards for OpenAI, Anthropic, Google DeepMind and Meta AI](docs/screenshot-companies.png)

![The Fact Check page: a question search box, suggested questions, and answer cards marked High Confidence with related models and sources](docs/screenshot-fact-check.png)

### Design

Dark, clean, and minimal — inspired by [micro1.ai](https://www.micro1.ai/):

- Near-black surfaces (`#0a0a0a`) with subtle white-alpha cards and hairline borders
- Violet brand accent (`#7065f0`)
- [Outfit](https://fonts.google.com/specimen/Outfit) geometric sans throughout, soft 10–14px corner rounding
- Small uppercase violet section kickers above each page title
- On phones the sidebar becomes a bottom tab bar

<img src="docs/screenshot-mobile.png" width="300" alt="Fact Check at phone width, with the five sections in a bottom tab bar">

![AI Fundamentals lesson 5, "How Language Models Work": the nine-lesson sidebar with progress, and a Predict widget completing "The cat sat on the"](docs/screenshot-course.png)

### Tech stack

- [Next.js](https://nextjs.org/) (App Router) with React and TypeScript
- [Tailwind CSS v4](https://tailwindcss.com/)
- [lucide-react](https://lucide.dev/) icons
- [Resend](https://resend.com/) for the feedback endpoint (`/api/feedback`)
- Deployed on [Vercel](https://vercel.com/)

### Running locally

```bash
cd web
npm install
npm run dev
```

Open http://localhost:3000.

For a production build: `npm run build && npm start`.

The feedback form reads three environment variables, all optional for local development: without `RESEND_API_KEY`, `/api/feedback` answers 503 and everything else works. `web/.env.example` lists them; copy it to `web/.env.local` to fill them in.

| Variable | Purpose |
|----------|---------|
| `RESEND_API_KEY` | [Resend](https://resend.com/) API key that sends the feedback email |
| `FEEDBACK_RECIPIENT` | Inbox for feedback; defaults to the author's |
| `RESEND_FROM` | Sender address verified in Resend; defaults to `onboarding@resend.dev` |

### Deploying

The `web/` directory is linked to the Vercel project `web`. GitHub shows no deployments for this repository's commits, so deploys go through the Vercel CLI:

```bash
cd web
npx vercel --prod
```

## Data

All model specs, pricing, benchmarks, and claims live in `web/data/` as typed TypeScript modules (`companies.ts`, `factcheck.ts`, `terms.ts`, `benchmarks.ts`, `lessons.ts`, `advancedLessons.ts`). Every claim traces back to a source listed in the Sources tab.

The app version and data-freshness date live in one place — `web/lib/appMeta.ts` — and are shown in the sidebar footer and on the Learn home page. Model and company information is current as of **August 2026** (v0.8.0, updated Aug 30, 2026). AI moves fast; always verify against primary sources.
