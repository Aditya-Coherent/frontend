# Content Overhaul — Optimus → Deep Research by CMI

This document maps every text element in the Optimus landing page to its research-agent-aligned replacement. The website is now **exclusively** for the multi-layer AI research agent built by Coherent Market Insights.

---

## Brand Identity

| Element | Old (Optimus) | New (Deep Research) |
|---------|---------------|---------------------|
| **Product Name** | Optimus | Deep Research |
| **Tagline** | Platform to Create | AI-Powered Market Intelligence |
| **Full Description** | The creative platform for teams who ship. Build, deploy, and scale with unprecedented velocity. | The AI research platform that thinks in layers. Baseline analysis, web-augmented research, and expert verification — all running in parallel. |
| **Logo Text** | Optimus TM | Deep Research |
| **Copyright** | 2025 Optimus | 2026 Coherent Market Insights |

---

## 1. Navigation

| Old | New |
|-----|-----|
| Features → `#features` | Capabilities → `#features` |
| How it works → `#how-it-works` | Pipeline → `#how-it-works` |
| Developers → `#developers` | API & Tools → `#developers` |
| Pricing → `#pricing` | Plans → `#pricing` |
| Sign in | Sign in |
| Start creating | Start Research → links to `/research` |

---

## 2. Hero Section

### Eyebrow
- **Old:** The platform for modern teams
- **New:** Multi-Layer AI Research Platform

### Headline
- **Old:** The platform to `create` / `build` / `scale` / `ship`
- **New:** The platform to `research` / `analyze` / `verify` / `deliver`

### Description
- **Old:** Your toolkit to stop configuring and start innovating. Securely build, deploy, and scale the best experiences.
- **New:** Three research layers run in parallel — from baseline LLM analysis to web-augmented synthesis to expert-grade verification. Every claim sourced, every insight scored, every assumption challenged.

### CTAs
- **Old:** Start free trial / Watch demo
- **New:** Start Research (→ `/research`) / Explore Pipeline (→ `#how-it-works`)

### Stats Marquee
| Old | New |
|-----|-----|
| 20 days saved on builds — NETFLIX | 7 dimensions of quality scoring per report |
| 98% faster deployment — STRIPE | 3 layers of progressive analysis depth |
| 300% throughput increase — LINEAR | 60+ banned competitor sources auto-filtered |
| 6x faster to ship — NOTION | T1/T2/T3 source credibility classification |

---

## 3. Features Section

### Header
- **Old:** Everything you need. Nothing you don't.
- **New:** Research that gets smarter at every layer.

### Feature 01 — Multi-Layer Analysis (was: Instant Deployment)
- **Title:** Multi-Layer Progressive Analysis
- **Description:** Three parallel research strategies — Baseline, Enhanced, and CMI Expert — each building deeper understanding. Compare quality scores, word counts, and source coverage across layers to see exactly how methodology impacts insight quality.
- **Visual:** Keep the deploy animation (loading bars → represents progressive layers)

### Feature 02 — Intelligent Web Research (was: AI-Native Workflows)
- **Title:** Intelligent Web Research
- **Description:** ReAct agents autonomously search, scrape, and synthesize from the open web. SearXNG aggregates Google, Bing, DuckDuckGo, Wikipedia, and Google Scholar — with DuckDuckGo as automatic fallback. Every source classified into Tier 1 (Gold), Tier 2 (Known), or Tier 3 (Unknown).
- **Visual:** Keep the AI visual (nodes/connections → represents search network)

### Feature 03 — Quality Evaluation (was: Real-time Collaboration)
- **Title:** Seven-Dimension Quality Scoring
- **Description:** Every report is evaluated across Factual Density, Source Grounding, Analytical Depth, Specificity, Insight Quality, Completeness, and Structure Quality. Pairwise layer comparisons show concrete improvements and evidence of quality progression.
- **Visual:** Keep the collab visual (data flow → represents scoring/comparison)

### Feature 04 — Source Verification (was: Enterprise Security)
- **Title:** Source Verification & Citation Control
- **Description:** 60+ competing research firms automatically filtered. Sources classified into credibility tiers — T1 (IDC, Reuters, Bloomberg, SEC, WHO, Nature), T2 (BBC, Forbes, BusinessWire), T3 (Unknown). Banned sources used for context but never cited.
- **Visual:** Keep the security visual (shield → represents verification)

---

## 4. How It Works Section

### Header
- **Old:** Three steps. Infinite possibilities.
- **New:** Three layers. Exponential depth.

### Step I — Baseline Analysis (was: Connect your tools)
- **Title:** Layer 0 — Baseline Analysis
- **Description:** Pure LLM reasoning with no external research. GPT-4o-mini generates a structured report from model knowledge alone — establishing a quality baseline for comparison. Fast, cheap, and surprisingly capable.
- **Code:**
```
import { deepResearch } from '@cmi/research'

const baseline = await deepResearch.run({
  topic: 'Global EV Battery Market',
  layer: 0,  // Baseline — no tools
  model: 'budget'
})
```

### Step II — Web-Augmented Research (was: Build your workflow)
- **Title:** Layer 1 — Enhanced Research
- **Description:** A ReAct agent with web search, page scraping, and source assessment tools. Iterates up to 3 times with self-review scoring, converging when quality reaches 7.5/10. Typically 15–25 tool calls per run.
- **Code:**
```
const enhanced = await deepResearch.run({
  topic: 'Global EV Battery Market',
  layer: 1,  // ReAct agent + search
  tools: ['search_web', 'scrape_page',
          'assess_source'],
  maxIterations: 3,
  convergenceThreshold: 7.5
})
```

### Step III — Expert Verification (was: Ship to production)
- **Title:** Layer 2 — CMI Expert Pipeline
- **Description:** Full four-phase knowledge pipeline: Plan → Research → Analyze → Write. Cross-verifies facts, resolves source conflicts, identifies contrarian risks, and produces expert-grade analysis. Uses reasoning models (GPT-5.2) for the final write phase.
- **Code:**
```
const expert = await deepResearch.run({
  topic: 'Global EV Battery Market',
  layer: 2,  // Full CMI pipeline
  phases: [
    'understand',  // → Research Plan
    'research',    // → Knowledge Base
    'analyze',     // → Verified + Insights
    'write'        // → Expert Report
  ]
})

console.log('Layers compared:', expert.comparison)
```

---

## 5. Infrastructure Section

### Header
- **Old:** Global by default.
- **New:** Built for depth, not speed.

### Description
- **Old:** Deploy once, run everywhere. Our edge network spans 17 data centers across 6 continents...
- **New:** Every research run executes three parallel analysis strategies, each with progressively deeper methodology. The CMI Expert layer alone runs four sequential phases — understanding the domain, gathering evidence, cross-verifying claims, and synthesizing expert-grade prose.

### Stats
| Old | New |
|-----|-----|
| 17 Data centers | 4 Pipeline Phases |
| 99.99% Uptime SLA | 7 Quality Dimensions |
| <50ms Global latency | 3 Parallel Layers |

### Locations List → Pipeline Phases
Replace the edge network location list with the 4 phases of the CMI Expert pipeline:
| Phase | Name | Description |
|-------|------|-------------|
| Phase 1 | UNDERSTAND | Topic analysis, research plan, 12–16 targeted questions with search queries |
| Phase 2 | RESEARCH | Concurrent web search, fact extraction, source scraping, gap-filling pass |
| Phase 3 | ANALYZE | Cross-verification, conflict resolution, insight generation, contrarian risks |
| Phase 4 | WRITE | Data-grounded prose, review scoring, refinement pass if score < 7.0 |

Header status: "All operational" → "Pipeline ready"

---

## 6. Metrics Section

### Header
- **Old:** Performance you can measure.
- **New:** Quality you can measure.

### Metrics
| Old | New |
|-----|-----|
| 2,847,392 API requests today | 7 — Quality dimensions scored per report |
| 99.99% Uptime this quarter | 60+ — Competitor sources auto-filtered |
| 23ms Average response time | 3 — Parallel research layers |
| 184 Countries served | 13 — Supported report frameworks |

### Live indicator
- **Old:** Live | [current time]
- **New:** Research Engine | [current time]

---

## 7. Integrations Section

### Header
- **Old:** Works with everything you already use. 200+ pre-built integrations.
- **New:** Powered by best-in-class data sources. Research-grade tools and models.

### Integration Items
Replace the generic integrations with actual tools/sources used:

**Row 1:**
| Name | Category |
|------|----------|
| OpenAI GPT-4o | Language Model |
| GPT-4.1 | Premium Model |
| GPT-5.2 | Reasoning Model |
| SearXNG | Meta-Search Engine |
| DuckDuckGo | Search Fallback |
| Google Scholar | Academic Search |

**Row 2 (reverse):**
| Name | Category |
|------|----------|
| Reuters | T1 Source |
| Bloomberg | T1 Source |
| SEC Filings | T1 Source |
| Nature | T1 Source |
| WHO | T1 Source |
| IDC | T1 Source |

---

## 8. Security Section

### Header
- **Old:** Trust is non-negotiable.
- **New:** Source integrity is non-negotiable.

### Description
- **Old:** Enterprise-grade security isn't optional...
- **New:** Market research is only as good as its sources. Deep Research classifies every source into credibility tiers, automatically filters 60+ competing research firms, and cross-verifies claims across multiple independent sources. Competitor data informs analysis but is never cited.

### Certifications → Source Tiers
- **Old:** SOC 2, ISO 27001, HIPAA, GDPR, CCPA
- **New:** Tier 1 Gold, Tier 2 Known, Tier 3 Unknown, Auto-Filtered, Cross-Verified

### Security Features → Source Controls
| Old | New |
|-----|-----|
| SOC 2 Type II — Independently audited security controls... | Tier 1 Gold Sources — IDC, Reuters, Bloomberg, SEC, WHO, Nature, and other premier sources verified for accuracy. |
| End-to-end encryption — AES-256 encryption... | Competitor Auto-Filtering — 60+ competing research firms (Grand View, MarketsandMarkets, Mordor Intelligence, etc.) automatically detected and excluded from citations. |
| Zero-trust architecture — Every request authenticated... | Cross-Verification — Facts from Tier 3 sources are cross-checked against Tier 1 and Tier 2 sources. Conflicts resolved by preferring higher-tier evidence. |
| GDPR & HIPAA — Full compliance... | Qualitative-Only Policy — No fabricated market sizes, percentages, or CAGR figures. All quantitative data comes from verified primary sources or is omitted. |

---

## 9. Developers Section

### Header
- **Old:** Built by devs. For devs.
- **New:** Built for analysts. Powered by APIs.

### Description
- **Old:** A thoughtfully designed SDK that gets out of your way...
- **New:** A comprehensive REST API with real-time SSE progress streaming. Start research programmatically, monitor layer-by-layer progress, and retrieve structured comparison reports with quality scores and cost breakdowns.

### Features Grid
| Old | New |
|-----|-----|
| TypeScript native — Full type safety... | REST API — FastAPI backend with structured JSON responses and SSE progress streaming. |
| Zero config — Sensible defaults... | Real-Time SSE — Layer-by-layer progress events: layer_start, layer_done, done. |
| Edge-ready — Runs anywhere... | Structured Output — Comparison reports with per-layer scores, content, costs, and executive summary. |
| 12KB gzipped — Lightweight... | Model Tiers — Standard, Premium, Budget, and Reasoning model configurations. |

### Code Tabs
**Tab 1: Start Research**
```
curl -X POST http://localhost:8000/api/research \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "Global EV Battery Market",
    "max_layer": 2
  }'

# Returns: { "job_id": "abc-123" }
```

**Tab 2: Monitor Progress**
```
curl -N http://localhost:8000/api/research/ \
  abc-123/progress

# SSE Events:
# data: {"layer":0,"status":"layer_start"}
# data: {"layer":0,"status":"layer_done"}
# data: {"layer":1,"status":"layer_start"}
# ...
# data: {"status":"done","success":true}
```

**Tab 3: Get Results**
```
curl http://localhost:8000/api/research/ \
  abc-123/result

# Returns comparison report:
# {
#   "layers": [...],
#   "evaluations": {...},
#   "layer_comparisons": [...],
#   "cost": {...},
#   "executive_summary": "..."
# }
```

### Links
- **Old:** Read the docs / View on GitHub
- **New:** API Documentation / View on GitHub

---

## 10. Testimonials Section

### Label
- **Old:** What people say
- **New:** Research in action

### Testimonials → Use Case Examples
| Quote | Author | Role | Company | Metric |
|-------|--------|------|---------|--------|
| "The three-layer comparison completely changed how we validate market assumptions. Layer 0 gives us the LLM baseline, Layer 1 adds real sources, and Layer 2 challenges everything we thought we knew." | Research Director | Market Intelligence | Healthcare Analytics Firm | 3x deeper analysis |
| "What impressed us most was the source verification. Automatically filtering out competitor reports and classifying every source into credibility tiers — that's exactly what our clients demand." | VP of Research | Strategic Advisory | Global Consulting Group | 60+ sources auto-filtered |
| "The CMI Expert pipeline's contrarian risk analysis caught blind spots our senior analysts missed. The four-phase approach — Plan, Research, Analyze, Write — mirrors our best manual workflows." | Chief Analyst | Competitive Intelligence | Fortune 500 Manufacturer | 4-phase expert pipeline |
| "Running all three layers in parallel and getting a quality comparison in minutes instead of days — that's the kind of productivity gain that justifies the entire platform." | Head of Strategy | Corporate Development | Private Equity Fund | 7-dimension quality scoring |

### Company Logos Marquee
- **Old:** Meridian Labs, Flux Systems, Beacon AI, etc.
- **New:** Market Intelligence, Strategic Advisory, Competitive Analysis, Equity Research, Industry Forecasting, Regulatory Intelligence, Supply Chain Analytics, Technology Assessment

---

## 11. Pricing Section

### Header
- **Old:** Simple, transparent pricing
- **New:** Simple, transparent research plans

### Plans
| Plan | Name | Price | Features |
|------|------|-------|----------|
| 01 | Explorer | $0/mo | Up to 5 research runs/month, Layer 0 (Baseline) only, Basic quality scores, Community support, GPT-4o-mini models |
| 02 | Analyst | $49/mo | Unlimited research runs, All 3 layers (Baseline + Enhanced + Expert), Full quality evaluation & comparison, Priority support, Standard model tier (GPT-4o), Research history & export |
| 03 | Enterprise | Custom | Everything in Analyst, Premium & Reasoning models (GPT-4.1, GPT-5.2), Custom report frameworks, API access with SSE streaming, Dedicated support & SLA, On-premise deployment option |

### Most Popular → Analyst (was Pro)

### Bottom Note
- **Old:** All plans include automatic updates, HTTPS, and DDoS protection.
- **New:** All plans include source verification, competitor filtering, and seven-dimension quality scoring.

---

## 12. CTA Section

### Headline
- **Old:** Ready to build something great?
- **New:** Ready to research something important?

### Description
- **Old:** Join thousands of teams shipping faster with Optimus. Start free, scale infinitely.
- **New:** From baseline analysis to expert-grade verification in minutes. Three layers of progressive depth, seven dimensions of quality scoring, and source credibility you can trust.

### CTAs
- **Old:** Start building free / Talk to sales
- **New:** Start Research Free (→ `/research`) / Talk to Sales

### Bottom Note
- **Old:** No credit card required
- **New:** No credit card required — 5 free research runs per month

---

## 13. Footer Section

### Brand Description
- **Old:** The platform for teams who ship. Build, deploy, and scale with unprecedented velocity.
- **New:** The AI research platform that thinks in layers. Multi-layer progressive analysis for market intelligence teams.

### Link Columns
**Product:**
- Features → `#features`
- Pipeline → `#how-it-works`
- Plans → `#pricing`
- Research Agent → `/research`

**Resources:**
- Documentation → `#developers`
- API Reference → `#developers`
- Source Tiers → `#security`
- Status → `#`

**Company:**
- About → `#`
- Blog → `#`
- Careers → `#` (badge: Hiring)
- Contact → `#`

**Legal:**
- Privacy → `#`
- Terms → `#`
- Security → `#security`

### Social Links
Keep: Twitter, GitHub, LinkedIn

### Bottom Bar
- **Old:** 2025 Optimus. All rights reserved.
- **New:** 2026 Coherent Market Insights. All rights reserved.
- **Status:** All systems operational (keep)

---

## Pages to Remove

These report-generator routes and their components should be deleted:

### Routes
- `/upload` — `app/upload/page.tsx`
- `/extract` — `app/extract/page.tsx`
- `/generate` — `app/generate/page.tsx`
- `/download` — `app/download/page.tsx`

### Components (report-generator only)
- `components/WizardLayout.tsx`
- `components/StepIndicator.tsx`
- `components/FileDropZone.tsx`
- `components/SectionPlanList.tsx`
- `components/ProgressStream.tsx`
- `components/ReportCard.tsx`

### Sidebar Updates
- Remove "Report Generator" nav link
- Remove wizard-mode settings (skipContent, topicOverride)
- Keep: Home, Research Agent, Research History, API status

---

## Report Types to Reference in Content

The research agent supports 13+ frameworks that should be mentioned where relevant:

- Porter's Five Forces
- PEST Analysis
- SWOT Analysis
- Market Dynamics
- Supply Chain Analysis
- Regulatory Analysis
- Pricing Analysis
- Risk Assessment
- Key Developments
- Market Attractiveness
- Economic Factors
- Trend Report
- General Market Report

---

## Evaluation Dimensions (for Features/Metrics content)

1. **Factual Density** — Specific, verifiable claims per paragraph
2. **Source Grounding** — Evidence attribution quality
3. **Analytical Depth** — Beyond surface-level reporting
4. **Specificity** — Named companies, regulations, dates, mechanisms
5. **Insight Quality** — Non-obvious, executive-level insights
6. **Completeness** — Coverage breadth, gap detection
7. **Structure Quality** — Adherence to canonical report frameworks
