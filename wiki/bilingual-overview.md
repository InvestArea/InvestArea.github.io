---
title: "InvestArea.github.io — Bilingual Overview & Navigation Guide (EN + AZ)"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: synthesis
languages: [en, az]
tags: [llm-wiki, bilingual, synthesis, github-pages, karabakh, agrotech, gis, obsidian]
created: 2026-12-20
updated: 2026-12-20
---

# InvestArea.github.io — Bilingual Master Synthesis & Navigation Guide (`wiki/bilingual-overview.md`)

> 🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**  
> **Repository:** `InvestArea/InvestArea.github.io` | **Live Portal:** `https://investarea.github.io` | **Catalog:** [`index.md`](index.md) | **Overview:** [`overview.md`](overview.md) | **Raw Sources:** [`raw/README.md`](raw/README.md) | **Log:** [`log.md`](log.md) | **Root Schemas:** [`../AGENTS.md`](../AGENTS.md) · [`../CLAUDE.md`](../CLAUDE.md)

---

## 🇬🇧 English — Complete Portal Synthesis & Navigation

### 1. Purpose & Live Ecosystem Role

**InvestArea.github.io** (`https://investarea.github.io`) serves as the public-facing GitHub Pages web portal of the **InvestArea** ecosystem (backed by `InvestArea/InvestArea`), digitizing agricultural land lease competitions in Azerbaijan's liberated Karabakh and East Zangezur territories under Presidential Decree No. 236 (`236 №-li Fərman`).

### 2. Portal Pages & Technical Capabilities Verified in Repo

| Portal Page | Role & Key Capabilities |
| :--- | :--- |
| `index.html` | Landing page, official project presentation, navigation, and authentication modals |
| `portal.html` | Unified Agro-Investment Portal: interactive Leaflet.js GIS map, Decree 236 rules, agronomic ROI analytics, competition lots, e-application wizard, and tracking cabinet |
| `register.html` | Identity center integrating SIMA Digital Signature, ASAN Imza, and myGov gateways |
| `admin.html` | Administrative evaluation panel: unified registry, 100-point scoring, 9-agency collegial voting, and Sentinel-2 NDVI monitoring |
| `admin-documents.html` | Document inspection panel: EKTIS farmer registry, AVIS tax clearance, cadastre extracts, and bank guarantees |
| `admin-parcels.html` | Cadastral parcels & satellite vegetation analytics dashboard |
| `pitch-deck.html`, `presentation.html`, `startup-pitch.html` | Digital conceptual & technical presentation decks |

- **GIS & QGIS Assets:** Dynamic coordinate inspection over `gis/karabakh_districts.geojson`, `gis/karabakh_waterways.geojson`, `gis/azerbaijan_villages_adm3.geojson`, and `gis/karabakh_parcels.geojson`, paired with archived QGIS projects [`../InvestArea.qgs`](../InvestArea.qgs) / [`../InvestArea.qgz`](../InvestArea.qgz) and [`../generate_gis_assets.py`](../generate_gis_assets.py).
- **SEO & PWA:** [`../robots.txt`](../robots.txt), [`../sitemap.xml`](../sitemap.xml), [`../opensearch.xml`](../opensearch.xml), [`../manifest.json`](../manifest.json), [`../service-worker.js`](../service-worker.js), [`../scripts/apply_architect_seo.py`](../scripts/apply_architect_seo.py).

### 3. Complete Navigation Map

- **Wiki Core:** [Index](index.md) · [3-Layer Overview](overview.md) · [Wiki Schema](AGENTS.md) · [Activity Log](log.md) · [Raw Sources Catalog](raw/README.md)
- **Repository Docs:** [README.md](../README.md) · [2-Minute Presentation Script (Root)](../InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) · [2-Minute Presentation Script (docs/)](../docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) · [Pentest Report (Root)](../pentest_report_final.md) · [Pentest Report (docs/)](../docs/pentest_report_final.md) · [UI/UX Design Tokens](../stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md)
- **11 Liberated Districts (`entities/`):** [Ağdam](entities/agdam.md) · [Füzuli](entities/fuzuli.md) · [Cəbrayıl](entities/cebrayil.md) · [Zəngilan](entities/zengilan.md) · [Qubadlı](entities/qubadli.md) · [Laçın](entities/lacin.md) · [Kəlbəcər](entities/kelbecer.md) · [Şuşa](entities/shusha.md) · [Xocavənd](entities/xocavend.md) · [Xocalı](entities/xocali.md) · [Tərtər](entities/terter.md)
- **8 State Agencies & Gateways (`entities/`):** [KTN](entities/ktn.md) · [İqtisadiyyat Nazirliyi](entities/iqtisadiyyat_nazirliyi.md) · [ƏMDX](entities/emdx.md) · [ANAMA](entities/anama.md) · [ETSN](entities/etsn.md) · [ADSEA](entities/adsea.md) · [DVX (AVİS)](entities/dovlet_vergi_xidmeti_avis.md) · [SİMA / ASAN İmza](entities/sima_ve_asan_imza.md)
- **11 Core Concepts (`concepts/`):** [Soil Bonitet](concepts/torpaq_boniteti_ve_qiymetlendirme.md) · [Irrigation](concepts/suvarma_ve_su_ehtiyatlari.md) · [Demining](concepts/minatemizleme_tehlukesizlik_statusu.md) · [LADM ISO 19152](concepts/ladm_iso19152.md) · [Agro Analytics & ROI](concepts/agro_analitika_ve_roi_skorinq.md) · [Sentinel-2 NDVI](concepts/sentinel2_ndvi_monitorinq.md) · [Cybersecurity & RBAC](concepts/kibertehlukesizlik_ve_rbac.md) · [Cooperative Clustering](concepts/kooperativ_klasterlesme.md) · [9-Agency Voting](concepts/kollegial_sesverme_9_qurum.md) · [Application Wizard](concepts/elektron_muraciet_ve_izleme_wizard.md) · [Decree 236 Leases](concepts/torpaq_icare_muqavileleri_ve_236_ferman.md)
- **4 Comparison Matrices (`comparisons/`):** [Districts & Lots](comparisons/agro_rayonlar_ve_lotlar_muqayisesi.md) · [Crops & ROI](comparisons/bitkiler_ve_aqrar_gelirlilik_roi.md) · [Irrigation Tech](comparisons/suvarma_texnologiyalari_damlama_pivot_yagis.md) · [State Agencies Mandates](comparisons/dovlet_qurumlari_ve_selahiyyet_bolgusu.md)
- **3 Strategic Syntheses (`synthesis/`):** [Agro-Investment Strategy](synthesis/karabakh_aqrar_investisiya_strategiyasi.md) · [Investor Roadmap](synthesis/investor_yol_xeritesi_step_by_step.md) · [Food Security & Export](synthesis/qarabag_erzaq_tehlukesizliyi_ve_ixrac_potensiali.md)

---

## 🇦🇿 Azərbaycan dili — Portal Sintezi və Naviqasiya Bələdçisi

### 1. Ekosistemdəki Rolu və Təyinatı

**InvestArea.github.io** (`https://investarea.github.io`) Qarabağ və Şərqi Zəngəzurda kənd təsərrüfatı təyinatlı torpaqlara investisiya cəlbini və müsabiqələrin rəqəmsallaşdırılmasını təmin edən **InvestArea** dövlət portalı ekosisteminin canlı GitHub Pages veb-tətbiqidir (əsas backend repozitoriyası: `InvestArea/InvestArea`).

### 2. Portal Səhifələri və Texnoloji İmkanlar

- **Əsas Səhifələr:** `index.html`, `portal.html` (CİS xəritəsi, 236 №-li Fərman, ROI kalkulyasiyası, müraciət və izləmə), `register.html` (SİMA, ASAN İmza, myGov), `admin.html` (100 ballıq skorinq, 9 qurum səsverməsi, Sentinel-2 NDVI), `admin-documents.html`, `admin-parcels.html`, `pitch-deck.html`, `presentation.html`, `startup-pitch.html`.
- **CİS və QGIS:** `gis/*.geojson` vektor layları üzərində dinamik koordinat təftişi, [`../InvestArea.qgs`](../InvestArea.qgs), [`../InvestArea.qgz`](../InvestArea.qgz) və ISO 19152 LADM / FAO SOLA uyğunluğu (`database/`).
- **SEO və PWA:** `robots.txt`, `sitemap.xml`, `opensearch.xml`, `manifest.json`, `service-worker.js`.

### 3. Sənədlər və Wiki Naviqasiyası

- **Wiki Əsasları:** [Məzmun Kataloqu](index.md) · [3-Qatlı İcmal](overview.md) · [Wiki Sxemi](AGENTS.md) · [Fəaliyyət Jurnalı](log.md) · [Xammal Mənbələr](raw/README.md)
- **Repozitoriya Sənədləri:** [README.md](../README.md) · [Spiker Mətni (Kök)](../InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) · [Spiker Mətni (`docs/`)](../docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) · [Pentest Hesabatı](../pentest_report_final.md) · [UI/UX Dizayn Sistemi](../stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md)

<!-- Obsidian & lint.py cross-reference compatibility -->
- [[index]], [[overview]], [[raw/README]], [[log]], [[wiki/AGENTS]]
