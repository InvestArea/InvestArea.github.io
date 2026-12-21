---
title: "InvestArea.github.io — Claude & LLM Agent Guide (CLAUDE.md)"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: schema
languages: [en, az]
tags: [llm-wiki, claude, agents, schema, github-pages, agrotech, karabakh, obsidian]
created: 2026-12-20
updated: 2026-12-20
---

# InvestArea.github.io — Claude & LLM Agent Guide (`CLAUDE.md`)

> 🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**  
> **Canonical Schema:** [`AGENTS.md`](AGENTS.md) | **Wiki Schema:** [`wiki/AGENTS.md`](wiki/AGENTS.md) | **Wiki Catalog:** [`wiki/index.md`](wiki/index.md)

---

## 🇬🇧 English — Portal Context & Bilingual LLM Wiki Instructions

**InvestArea.github.io** (`InvestArea/InvestArea.github.io`) is the official GitHub Pages web portal (`https://investarea.github.io`) for the Karabakh and East Zangezur Agricultural Investment and Land Competition System, paired with the backend repository `InvestArea/InvestArea`.

### Verified Repository Components

- **Web Portal Pages:** [`index.html`](index.html), [`portal.html`](portal.html), [`register.html`](register.html), [`admin.html`](admin.html), [`admin-documents.html`](admin-documents.html), [`admin-parcels.html`](admin-parcels.html), [`pitch-deck.html`](pitch-deck.html), [`presentation.html`](presentation.html), [`startup-pitch.html`](startup-pitch.html).
- **GIS / QGIS & Database Assets:** `gis/` (`karabakh_districts.geojson`, `karabakh_waterways.geojson`, `azerbaijan_villages_adm3.geojson`, `karabakh_parcels.geojson`), [`InvestArea.qgs`](InvestArea.qgs), [`InvestArea.qgz`](InvestArea.qgz), [`generate_gis_assets.py`](generate_gis_assets.py), `database/`.
- **SEO & PWA Infrastructure:** [`robots.txt`](robots.txt), [`sitemap.xml`](sitemap.xml), [`opensearch.xml`](opensearch.xml), [`manifest.json`](manifest.json), [`service-worker.js`](service-worker.js), [`scripts/apply_architect_seo.py`](scripts/apply_architect_seo.py).
- **Repository Markdown Docs:** [`README.md`](README.md), [`InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md`](InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md), [`docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md`](docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md), [`pentest_report_final.md`](pentest_report_final.md), [`docs/pentest_report_final.md`](docs/pentest_report_final.md), [`stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md`](stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md).

### Mandatory LLM Wiki Rules for Agents

1. **Follow 3-Layer Karpathy LLM Wiki Architecture** defined in [`AGENTS.md`](AGENTS.md) and [`wiki/AGENTS.md`](wiki/AGENTS.md).
2. **Bilingual (EN + AZ):** Write complete English and Azerbaijani content on all schema, index, overview, raw-index, and synthesis guide pages.
3. **100% Grounded & Non-Destructive:** Only reference verified files and facts; preserve all existing domain wiki pages and portal HTML/JS/GIS source files.
4. **Log Every Wiki Operation:** Append chronological entries (`## [YYYY-MM-DD] <ingest|query|lint> | ...`) to [`wiki/log.md`](wiki/log.md) and verify with `python3 wiki/tools/lint.py`.

---

## 🇦🇿 Azərbaycan dili — Portal Konteksti və İkidilli LLM Wiki Təlimatları

**InvestArea.github.io** (`InvestArea/InvestArea.github.io`) Qarabağ və Şərqi Zəngəzur üzrə Aqrar İnvestisiya və Torpaq Müsabiqələri Sisteminin rəsmi GitHub Pages veb-portalı (`https://investarea.github.io`) və `InvestArea/InvestArea` backend repozitoriyasının canlı veb-ekosistemidir.

### Təsdiqlənmiş Repozitoriya Komponentləri

- **Veb-Portal Səhifələri:** `index.html`, `portal.html`, `register.html`, `admin.html`, `admin-documents.html`, `admin-parcels.html`, `pitch-deck.html`, `presentation.html`, `startup-pitch.html`.
- **CİS / QGIS və Verilənlər Bazası:** `gis/`, `InvestArea.qgs`, `InvestArea.qgz`, `generate_gis_assets.py`, `database/`.
- **SEO və PWA İnfrastrukturu:** `robots.txt`, `sitemap.xml`, `opensearch.xml`, `manifest.json`, `service-worker.js`, `scripts/apply_architect_seo.py`.
- **Markdown Sənədləri:** [`README.md`](README.md), [`InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md`](InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md), [`docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md`](docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md), [`pentest_report_final.md`](pentest_report_final.md), [`docs/pentest_report_final.md`](docs/pentest_report_final.md), [`stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md`](stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md).

### Agentlər üçün Məcburi Qaydalar

1. [`AGENTS.md`](AGENTS.md) və [`wiki/AGENTS.md`](wiki/AGENTS.md) ilə müəyyən edilmiş 3-qatlı Karpathy LLM Wiki arxitekturasına əməl edin.
2. Bütün yeni/yenilənən idarəetmə, kataloq və icmal sənədlərini **İngilis + Azərbaycan** dillərində hazırlayın.
3. Mövcud sahə səhifələrini və portal fayllarını qoruyun; bütün keçidləri `python3 wiki/tools/lint.py` ilə yoxlayın və [`wiki/log.md`](wiki/log.md) jurnalına yazın.
