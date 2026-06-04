---
id: MKT-VOC-001
title: Voice of Customer Research — Firecrawl Research Lite
tags: [voc, research, copy, customer-language, reddit, amazon]
date: 2026-06-04
related: [MKT-CPY-001, MKT-CPY-002, MKT-CRE-001]
---

# Voice of Customer Research — Firecrawl Research Lite

Mine the internet for real customer language before writing any ad copy. This is what separates copy that sounds AI from copy that converts.

**Rule: Never write ad copy without 30 minutes of VOC research first.**

---

## The 4 Sources

| Source | Gold For | Best Patterns |
|--------|----------|---------------|
| **Reddit** | Emotional pain language, hot takes | "[product] doesn't work" / "[product] changed my life" |
| **Amazon Reviews** | Objections + transformation moments | 1-star = deal-breakers; 5-star = "the moment it clicked" |
| **YouTube Comments** | Credibility cues | Comments with 50+ likes = validated pain/outcome |
| **Competitor Ads/Pages** | Proven angles | Ads running 60+ days in Meta Ad Library = winning |

---

## Research Prompt

```
You are a research analyst. Extract real customer language from these URLs.

URL: [source]

PAIN LANGUAGE (5 phrases customers use to describe the problem):
1. [exact quote in their words]

DREAM OUTCOME (5 phrases describing the after-state):
1. [exact quote]

OBJECTIONS (3 reasons people don't buy):
1. [exact quote]

UNEXPECTED INSIGHTS (emotions, identity claims, specific events, weird behaviors):
1. ...

DO NOT paraphrase. Use exact quotes. Mark paraphrased material with [PARA].
```

---

## Output Format (save as brain chunk)

```markdown
---
id: VOC-[NICHE]-001
title: [Niche] Voice of Customer Research
tags: [voc, research, niche-name]
date: [YYYY-MM-DD]
sources: [list of URLs]
related: [related chunks]
---

# Pain Language
[exact quotes]

# Dream Outcome
[exact quotes]

# Objections
[exact quotes]

# Insights
[surprising patterns]
```

Save to `.brain/voc/[niche]-voc-001.md`

---

## How To Use With Ad Copy

1. Run VOC research on 3-4 sources (30 min)
2. Pull the best pain phrases and transformation language
3. Feed directly into Copywriter Lite RMBC (R = Research field)
4. The copy will use the audience's own words — not AI approximations

*Skill: firecrawl-research-lite. Upgrade to Firecrawl MCP for batch scraping.*
