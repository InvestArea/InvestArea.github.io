---
title: "InvestArea.github.io — 3-Layer LLM Wiki Overview (wiki/overview.md)"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: overview
languages: [en, az]
tags: [llm-wiki, overview, architecture, github-pages, agrotech, karabakh]
created: 2026-12-20
updated: 2026-12-20
---

# InvestArea.github.io — LLM Wiki Architecture Overview (`wiki/overview.md`)

> 🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**  
> **Navigation:** [Wiki Index](index.md) · [Bilingual Master Guide](bilingual-overview.md) · [Raw Sources](raw/README.md) · [Activity Log](log.md) · [Wiki Schema](AGENTS.md) · [Root AGENTS](../AGENTS.md) · [Root CLAUDE](../CLAUDE.md) · [Repo README](../README.md)

---

## 🇬🇧 English — Architectural Summary

**InvestArea.github.io** (`InvestArea/InvestArea.github.io`) hosts the live GitHub Pages web portal (`https://investarea.github.io`) for the Digital Agricultural Investment & Land Competition Ecosystem in Karabakh and East Zangezur. Its LLM Wiki connects portal modules, GeoJSON/QGIS datasets, legal decrees, state agency mandates, and security findings in an Obsidian-compatible bilingual graph.

### Karpathy 3-Layer Breakdown

| Layer | Location | Purpose |
| :--- | :--- | :--- |
| **Layer 1: Raw Sources** | [`raw/README.md`](raw/README.md) & portal files (`*.html`, `gis/`, `database/`, `docs/`) | Immutable portal pages, GeoJSON/QGIS files, SQL schemas, and raw notes |
| **Layer 2: The Wiki** | [`index.md`](index.md), [`overview.md`](overview.md), [`bilingual-overview.md`](bilingual-overview.md), [`log.md`](log.md), `entities/` (19), `concepts/` (11), `comparisons/` (4), `synthesis/` (3) | Synthesized, cross-linked bilingual knowledge base |
| **Layer 3: The Schema** | [`../AGENTS.md`](../AGENTS.md), [`../CLAUDE.md`](../CLAUDE.md), [`AGENTS.md`](AGENTS.md) | Governance, Ingest/Query/Lint workflows, frontmatter, and linking rules |

### Key Knowledge Hubs

- **Master Bilingual Navigation:** [Bilingual Overview & Navigation Guide](bilingual-overview.md)
- **Districts & State Institutions:** [Ağdam](entities/agdam.md) · [Füzuli](entities/fuzuli.md) · [Cəbrayıl](entities/cebrayil.md) · [Zəngilan](entities/zengilan.md) · [KTN](entities/ktn.md) · [ƏMDX](entities/emdx.md) · [ANAMA](entities/anama.md) · [ADSEA](entities/adsea.md)
- **Core Concepts:** [LADM ISO 19152](concepts/ladm_iso19152.md) · [Soil Bonitet](concepts/torpaq_boniteti_ve_qiymetlendirme.md) · [9-Agency Collegial Voting](concepts/kollegial_sesverme_9_qurum.md) · [Cybersecurity & RBAC](concepts/kibertehlukesizlik_ve_rbac.md)
- **Repo Documentation:** [README.md](../README.md) · [Presentation Script (Root)](../InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) · [Pentest Report](../pentest_report_final.md) · [UI/UX Design Spec](../stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md)

---

## 🇦🇿 Azərbaycan dili — Memarlıq İcmalı

**InvestArea.github.io** (`InvestArea/InvestArea.github.io`) Qarabağ və Şərqi Zəngəzur üzrə Rəqəmsal Aqrar İnvestisiya və Torpaq Müsabiqələri Portalının (`https://investarea.github.io`) rəsmi GitHub Pages veb-tətbiqi və şəbəkəli bilik bazasıdır.

### 3-Qatlı Strukturlaşdırma

- **Qat 1 (Xammal Mənbələr):** [`raw/README.md`](raw/README.md) daxilindəki 8 ilkin sənəd və portalın `*.html`, `gis/`, `database/`, `docs/` aktivləri.
- **Qat 2 (Wiki):** [`index.md`](index.md), [`overview.md`](overview.md), [`bilingual-overview.md`](bilingual-overview.md), [`log.md`](log.md), `entities/` (19), `concepts/` (11), `comparisons/` (4) və `synthesis/` (3) səhifələri.
- **Qat 3 (Sxem):** [`../AGENTS.md`](../AGENTS.md), [`../CLAUDE.md`](../CLAUDE.md) və [`AGENTS.md`](AGENTS.md).

### Əlaqəli Səhifələr (`[[wikilinks]]`)
- [[index]], [[bilingual-overview]], [[raw/README]], [[log]], [[wiki/AGENTS]]
