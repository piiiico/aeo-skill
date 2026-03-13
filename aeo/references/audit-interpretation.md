# AEO Audit Interpretation Guide

This guide explains how to read AEO audit results and understand what each score means.

---

## Overall Score

**Total: 0–100 points**

| Grade | Score  | Interpretation |
|-------|--------|----------------|
| A     | 85–100 | Excellent AI visibility. Well-structured for AI citation. Small improvements available. |
| B     | 70–84  | Good foundation. AI can understand and cite the site. 2–3 targeted improvements will push to A. |
| C     | 55–69  | Partial optimization. AI sometimes cites the site but misses key queries. Schema and content gaps. |
| D     | 40–54  | Low AI visibility. Major gaps in schema, entity clarity, or technical access. |
| E     | 25–39  | Very poor AI presence. Likely blocked or structurally unclear to AI systems. |
| F     | 0–24   | Not AI-ready. Likely blocks crawlers or has no machine-readable content. |

---

## Schema Score (0–25 points)

Points are awarded for each schema type present and complete:

| Schema Element | Points | Priority |
|---------------|--------|----------|
| LocalBusiness (or specific subtype) | 4 | Critical |
| Specific @type (Dentist, Attorney, etc.) vs generic | +2 bonus | High |
| AggregateRating with ratingValue + reviewCount | 3 | High |
| openingHoursSpecification | 2 | Medium |
| priceRange | 2 | Medium |
| geo coordinates | 1 | Low |
| contactPoint | 1 | Low |
| FAQPage with ≥2 questions | 4 | High |
| Service schema | 2 | Medium |
| Person schema (named practitioners) | 2 | Medium |
| HowTo schema | 2 | Medium |
| Article/BlogPosting with datePublished | 2 | Medium |
| Organization with sameAs links | 3 | High |
| SpeakableSpecification | 1 | Low |
| BreadcrumbList | 1 | Low |

**Diagnosis by score:**
- **20–25**: Schema is comprehensive — AI has rich structured context
- **12–19**: Core schema present but missing key types (FAQ, rating, etc.)
- **6–11**: Basic or generic schema only — missing entity details
- **0–5**: Little to no schema — AI must guess from page text

---

## Meta Score (0–20 points)

| Meta Element | Points |
|-------------|--------|
| `<title>` present, 20–60 chars, includes business name | 4 |
| `<meta name="description">` present, 50–160 chars | 4 |
| Description is a complete standalone sentence (not truncated) | 2 |
| `og:title` set | 2 |
| `og:description` set | 2 |
| `og:image` set | 2 |
| `og:type` set | 1 |
| Canonical URL set | 2 |
| Viewport meta (mobile-responsive) | 1 |

**Common meta issues:**
- Title is just the business name with no service/location context
- Description is truncated mid-sentence (ends with "...")
- No Open Graph tags (AI previews use these for rich sharing)
- Missing canonical causes AI to see duplicate content

---

## Content Score (0–20 points)

| Content Signal | Points |
|---------------|--------|
| Business name in `<h1>` | 2 |
| Address visible as page text | 2 |
| Phone number visible | 2 |
| Email visible | 1 |
| "Definition paragraph" (self-description: "X is a Y in Z") | 3 |
| Service list with descriptions | 3 |
| Price information | 3 |
| Team/practitioner info | 2 |
| Structured HTML (article, section, main, nav, aside) | 1 |
| Clean URLs (no query strings, no ID-only slugs) | 1 |

**Content interpretation:**
- **16–20**: Entity-complete — AI can confidently describe this business
- **10–15**: Core entity present, missing details that would improve citation confidence
- **5–9**: Weak entity — AI struggles to describe what the business does and where
- **0–4**: Entity-incomplete — AI cannot reliably cite this business

---

## Technical Score (0–20 points)

| Technical Element | Points |
|------------------|--------|
| HTTPS | 3 |
| robots.txt present | 2 |
| AI crawlers not blocked (GPTBot, ClaudeBot, PerplexityBot) | 3 |
| sitemap.xml present | 2 |
| sitemap.xml has ≥5 URLs | 1 |
| llms.txt present | 4 |
| Load time < 3 seconds | 2 |
| Compressed response | 1 |
| Mobile viewport meta | 2 |

**Critical issues (fix immediately):**
- robots.txt blocks all crawlers (`Disallow: /` for `*`) → AI cannot see any content
- No HTTPS → AI systems deprioritize insecure origins
- Explicit AI bot blocks (`GPTBot Disallow: /`) → The specific AI cannot cite the site

**High-value quick wins:**
- llms.txt: 30-minute creation → +4 technical points, significant AI understanding boost
- sitemap.xml: auto-generate via CMS → +3 points, better content discovery

---

## AI Signals Score (0–15 points)

| AI Signal | Points |
|-----------|--------|
| Content freshness signals (date visible, recently updated) | 3 |
| Author attribution (named author on content) | 2 |
| Statistics with cited sources | 2 |
| Citation phrases ("according to", "per", "kilde:") | 1 |
| Does NOT block AI crawlers in robots.txt | 3 |
| Direct-answer paragraphs (explicit Q&A format) | 2 |
| Entity completeness (name + address + phone + email) | 2 |

**What AI signals measure:**
AI systems assign higher confidence scores to content that signals:
- **Trustworthiness**: Author names, source citations, institutional backing
- **Freshness**: Recent dates, "updated" notices, current statistics
- **Specificity**: Direct answers to questions, not vague promises
- **Completeness**: Enough entity information to verify and cite

---

## Reading an Audit Report

When interpreting an audit, look for:

1. **The dimension with the biggest gap** → highest-impact improvement area
2. **Issues vs. recommendations** → issues block score points; recommendations are bonuses
3. **Quick wins** → low effort, high points (llms.txt, simple schema additions, meta tags)
4. **Structural blockers** → must be resolved before other improvements have effect

**Sample interpretation:**
```
Total: 52/100 — Grade D

Schema: 8/25    ← Biggest gap: only basic LocalBusiness, no FAQ, no rating
Meta: 14/20     ← Good, description could be improved
Content: 16/20  ← Strong: entity complete, service list present
Technical: 10/20 ← No llms.txt, no sitemap
AI Signals: 4/15 ← Missing freshness signals, no statistics, no author attribution

Priority:
1. Add FAQPage schema (+4–6 points)
2. Create llms.txt (+4 technical points)
3. Add AggregateRating schema (+3 points)
4. Add dateModified + author to content (+3 AI signal points)
```

---

## Common Patterns by Industry

**Service businesses (dentists, lawyers, plumbers):**
- Typically weak on: FAQPage schema, AggregateRating, llms.txt
- Typically strong on: Entity completeness (contact info visible)
- Quick win: FAQPage schema + AggregateRating = +7 points

**E-commerce:**
- Typically weak on: LocalBusiness (often not applicable), entity completeness
- Typically strong on: Product schema (if implemented), price info
- Quick win: Organization schema with sameAs + llms.txt = +7 points

**SaaS / Tech:**
- Typically weak on: Entity clarity, direct answers
- Typically strong on: Technical (HTTPS, fast load, sitemap)
- Quick win: llms.txt (extensive) + FAQPage = +8 points

**Content / Media:**
- Typically weak on: Author attribution, dateModified
- Typically strong on: Article schema (if CMS exports it)
- Quick win: Ensure dateModified in all Article schema + visible author = +5 AI signal points
