---
title: "InvestArea.github.io — LLM Wiki Schema & Agent Guidelines (AGENTS.md)"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, agents, github-pages, agrotech, karabakh, gis, obsidian]
created: 2026-12-20
updated: 2026-12-20
---

# InvestArea.github.io — LLM Wiki Schema & Agent Guidelines (`AGENTS.md`)

> 🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**  
> **Repository:** `InvestArea/InvestArea.github.io` | **Live Portal:** `https://investarea.github.io` | **Wiki Root:** [`wiki/`](wiki/index.md) | **Companion Guide:** [`CLAUDE.md`](CLAUDE.md) | **Project Overview:** [`README.md`](README.md)

---

## 🇬🇧 English — Karpathy 3-Layer LLM Wiki Architecture & Rules

This repository hosts the live GitHub Pages web portal (`https://investarea.github.io`) for the **InvestArea** Digital Agricultural Investment & Land Competition Ecosystem in Karabakh and East Zangezur, alongside a persistent, bilingual (**English + Azerbaijani**) LLM Wiki under [`wiki/`](wiki/index.md).

### 1. The 3 Layers

1. **Layer 1 — Raw Sources (Immutable):**
   - Portal HTML/JS/CSS (`index.html`, `portal.html`, `register.html`, `admin.html`, `admin-documents.html`, `admin-parcels.html`, `pitch-deck.html`, `presentation.html`, `startup-pitch.html`), GIS GeoJSON/QGIS datasets (`gis/`, `InvestArea.qgs`, `InvestArea.qgz`), SQL schemas (`database/`), SEO manifests (`robots.txt`, `sitemap.xml`, `opensearch.xml`), Markdown reports, and immutable raw summaries inside [`wiki/raw/`](wiki/raw/README.md).
   - **Rule:** Never overwrite or delete original source documents, portal pages, or GIS/SQL assets during wiki maintenance. Catalog all raw sources in [`wiki/raw/README.md`](wiki/raw/README.md).
2. **Layer 2 — The Wiki (Synthesized Knowledge Base):**
   - [`wiki/index.md`](wiki/index.md) — Central bilingual catalog linking every wiki page and repo `.md` document.
   - [`wiki/bilingual-overview.md`](wiki/bilingual-overview.md) — Master bilingual synthesis & navigation guide.
   - [`wiki/overview.md`](wiki/overview.md) — Concise 3-layer architectural overview.
   - [`wiki/log.md`](wiki/log.md) — Append-only chronological operation log (`ingest`, `query`, `lint`).
   - Domain folders: `wiki/entities/`, `wiki/concepts/`, `wiki/comparisons/`, `wiki/synthesis/`.
3. **Layer 3 — The Schema (Governance & Workflows):**
   - [`AGENTS.md`](AGENTS.md) (this file), [`CLAUDE.md`](CLAUDE.md), and [`wiki/AGENTS.md`](wiki/AGENTS.md) define the rules, YAML frontmatter standard, bilingual policy, and Obsidian linking conventions.

### 2. Core Operations

- **Ingest (`ingest`):** Read new raw documents/portal updates -> catalog in [`wiki/raw/README.md`](wiki/raw/README.md) -> update affected `entities/`, `concepts/`, `comparisons/`, `synthesis/` pages -> update [`wiki/index.md`](wiki/index.md) -> append `## [YYYY-MM-DD] ingest | ...` to [`wiki/log.md`](wiki/log.md).
- **Query (`query`):** Consult [`wiki/index.md`](wiki/index.md) and [`wiki/bilingual-overview.md`](wiki/bilingual-overview.md) -> cross-check relevant pages -> persist durable analyses under `wiki/synthesis/` or `wiki/comparisons/` and register in `wiki/index.md`.
- **Lint (`lint`):** Run `python3 wiki/tools/lint.py` and verify zero broken links, zero orphan pages, valid YAML frontmatter, and bilingual EN + AZ alignment -> append `## [YYYY-MM-DD] lint | ...` to [`wiki/log.md`](wiki/log.md).

### 3. Bilingual (EN + AZ), Frontmatter & Obsidian Linking Rules

- **Bilingual Policy:** Every newly created or upgraded wiki navigation/schema/synthesis page MUST contain complete content in **both English (🇬🇧) and Azerbaijani (🇦🇿)**. Never invent fake pages, datasets, or metrics.
- **YAML Frontmatter (mandatory on every `wiki/*.md` page):**
  ```yaml
  ---
  title: "..."
  repo: "InvestArea/InvestArea.github.io"
  organization: "InvestArea"
  type: index | overview | entity | concept | synthesis | raw-index | log | schema
  languages: [en, az]
  tags: [llm-wiki, ...]
  created: 2026-12-20
  updated: 2026-12-20
  ---
  ```
- **Obsidian Linking:** Use relative markdown links `[Label](relative/path.md)` so links work cleanly in both standalone vaults and multi-repo Organization vaults without `index.md`/`log.md` filename collisions, while preserving existing `[[wikilinks]]` for `wiki/tools/lint.py` and `wiki/tools/search.py`.

---

## 🇦🇿 Azərbaycan dili — Karpathy 3-Qatlı LLM Wiki Arxitekturası və Qaydaları

Bu repozitoriya Qarabağ və Şərqi Zəngəzur üzrə **InvestArea** rəqəmsal aqrar investisiya və torpaq müsabiqələri ekosisteminin canlı GitHub Pages veb-portalını (`https://investarea.github.io`) və [`wiki/`](wiki/index.md) altında yerləşən davamlı, ikidilli (**İngilis + Azərbaycan**) LLM Wiki bilik bazasını saxlayır.

### 1. Üç Qat (3 Layers)

1. **Qat 1 — Xammal Mənbələr (Toxunulmaz):** Portal HTML/JS/CSS səhifələri (`index.html`, `portal.html`, `register.html`, `admin.html`, `admin-documents.html`, `admin-parcels.html`, `pitch-deck.html`), CİS GeoJSON/QGIS faylları (`gis/`, `InvestArea.qgs`), SQL sxemləri (`database/`), SEO faylları (`robots.txt`, `sitemap.xml`, `opensearch.xml`), Markdown hesabatlar və [`wiki/raw/`](wiki/raw/README.md) sənədləri.
2. **Qat 2 — Wiki:** [`wiki/index.md`](wiki/index.md), [`wiki/bilingual-overview.md`](wiki/bilingual-overview.md), [`wiki/overview.md`](wiki/overview.md), [`wiki/log.md`](wiki/log.md), `entities/`, `concepts/`, `comparisons/`, `synthesis/`.
3. **Qat 3 — Sxem:** [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md) və [`wiki/AGENTS.md`](wiki/AGENTS.md).

### 2. Əsas Əməliyyatlar (`Ingest`, `Query`, `Lint`)

- **Ingest:** Yeni mənbəni [`wiki/raw/README.md`](wiki/raw/README.md) kataloqunda qeyd et -> sahə səhifələrini və [`wiki/index.md`](wiki/index.md) kataloqunu yenilə -> [`wiki/log.md`](wiki/log.md) jurnalına əlavə et.
- **Query:** [`wiki/index.md`](wiki/index.md) və [`wiki/bilingual-overview.md`](wiki/bilingual-overview.md) üzərindən sintez apar.
- **Lint:** `python3 wiki/tools/lint.py` icra et -> nəticəni [`wiki/log.md`](wiki/log.md) jurnalına yaz.

### 3. Qorunma və Obsidian Keçid Qaydaları

- Mövcud zəngin wiki səhifələrini və canlı portal fayllarını heç vaxt silməyin və ya zədələməyin.
- Çox-repo Təşkilat vault-larında toqquşmasız işləmək üçün nisbi markdown keçidlərindən `[Etiket](nisbi/yol.md)` istifadə edin; `wiki/tools/lint.py` uyğunluğu üçün mövcud `[[wikilinks]]` keçidlərini qoruyun.
