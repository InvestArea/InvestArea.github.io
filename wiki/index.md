---
title: "InvestArea.github.io — Bilingual LLM Wiki Index (EN + AZ)"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: index
languages: [en, az]
tags: [llm-wiki, index, catalog, github-pages, agrotech, karabakh, ladm, ektis, obsidian]
created: 2026-10-27
updated: 2026-12-20
---

# InvestArea.github.io Knowledge Base — Bilingual Master Catalog (`wiki/index.md`)
# InvestArea.github.io Bilik Bazası — İkidilli Əsas Məzmun Kataloqu (`wiki/index.md`)

> 🇬🇧 **Welcome!** Central bilingual catalog of all cross-linked wiki pages, raw sources, and portal documentation for **InvestArea.github.io** (`https://investarea.github.io`).  
> 🇦🇿 **Xoş gəlmisiniz!** Bu fayl InvestArea veb-portal ekosistemi üzrə toplanmış, çarpaz əlaqələndirilmiş bütün rəsmi wiki səhifələrinin və repozitoriya sənədlərinin mərkəzi ikidilli naviqatorudur.  
> **Schema & Governance / Sxem və İdarəetmə:** [`../AGENTS.md`](../AGENTS.md) · [`../CLAUDE.md`](../CLAUDE.md) · [`AGENTS.md`](AGENTS.md) · `[[wiki/AGENTS|AGENTS.md]]`

---

## 0. Bilingual Navigation & Governance / İkidilli Naviqasiya və İdarəetmə

- [**Bilingual Overview & Navigation Guide (EN + AZ)**](bilingual-overview.md) (`[[bilingual-overview]]`) — Master synthesis & bilingual navigation map across the live GitHub Pages portal, GIS layers, districts, state agencies, and LADM/EKTIS architecture.
- [**3-Layer Wiki Overview**](overview.md) (`[[overview]]`) — Karpathy 3-layer LLM Wiki architecture summary (Raw Sources -> Wiki -> Schema).
- [**Raw Sources Catalog**](raw/README.md) (`[[raw/README]]`) — Layer 1 inventory of immutable raw summaries, portal pages, GeoJSON/QGIS assets, and SQL schemas.
- [**Wiki Activity Log**](log.md) (`[[wiki/log|log.md]]`) — Append-only chronological record of `ingest`, `query`, and `lint` operations.
- [**Root Schema (`AGENTS.md`)**](../AGENTS.md) & [**Claude Guide (`CLAUDE.md`)**](../CLAUDE.md) — Layer 3 bilingual rules, YAML frontmatter standard, and Obsidian linking policy.
- [**Wiki Schema (`wiki/AGENTS.md`)**](AGENTS.md) (`[[wiki/AGENTS|AGENTS.md (Sxem)]]`) — Local wiki procedures and domain rules.
- `wiki/tools/search.py` — Terminal keyword and tag search utility (`python3 wiki/tools/search.py`).
- `wiki/tools/lint.py` — Wiki integrity, broken-link, and orphan-page linter (`python3 wiki/tools/lint.py`).

### Repository Top-Level & Docs Markdown Files / Kök və `docs/` Markdown Sənədləri

- [`README.md`](../README.md) — Live web-portal overview (`https://investarea.github.io`), portal pages table, GIS/QGIS assets, and tech stack.
- [`InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md`](../InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) — 2-minute presentation teleprompter script (`00:00–02:00`, root copy).
- [`docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md`](../docs/InvestArea_2_Deqiqelik_Tam_Teqdimat_Metni.md) — 2-minute presentation teleprompter script (`docs/` copy).
- [`pentest_report_final.md`](../pentest_report_final.md) — Final penetration re-test report (`F-01`–`F-13`, Follow-ups `A`–`H`, OWASP Top 10).
- [`docs/pentest_report_final.md`](../docs/pentest_report_final.md) — Penetration re-test report (`docs/` copy).
- [`stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md`](../stitch_website_ui_ux_interface_design/qaraba_aqrar_i_nvestisiya/DESIGN.md) — UI/UX design tokens, color palette, and typography specification.

---

## 1. Raw Sources / Xammal Mənbələr (`raw/`)

- [Raw Sources Index](raw/README.md) — Bilingual Layer 1 catalog / Qat 1 xammal mənbələr kataloqu.
- [[raw/musabiqe_sherteri|Müsabiqə Qaydaları və Şərtləri]] ([raw/musabiqe_sherteri.md](raw/musabiqe_sherteri.md)) — *Competition Rules:* Presidential Decree No. 236, participant requirements, and 100-point criteria / 236 №-li Prezident Fərmanı, iştirakçı tələbləri və 100 ballıq meyarlar.
- [[raw/ladm_iso19152_kadastr_standarti|ISO 19152 LADM & FAO SOLA]] ([raw/ladm_iso19152_kadastr_standarti.md](raw/ladm_iso19152_kadastr_standarti.md)) — *Cadastre Standard:* Land cadastre, RRR rights, and PostgreSQL schema / Torpaq kadastrı, hüquqlar (RRR) və PostgreSQL verilənlər bazası standartı.
- [[raw/ektis_integrasiya_texniki_telebleri|Dövlət Sistemləri ilə İnteqrasiya]] ([raw/ektis_integrasiya_texniki_telebleri.md](raw/ektis_integrasiya_texniki_telebleri.md)) — *State Integrations:* EKTIS farmer registry, AVIS tax clearance, ANAMA mine zones, EMDX cadastre / EKTİS fermer reyestri, AVİS vergi arayışları, ANAMA mina zonaları və ƏMDX kadastrı.
- [[raw/karabakh_agro_geoinformation_data|CİS və QGIS Layihə Spesifikasiyası]] ([raw/karabakh_agro_geoinformation_data.md](raw/karabakh_agro_geoinformation_data.md)) — *GIS & QGIS Spec:* Vector GeoJSON layers, districts, waterways, and coordinate inspection / Vektor GeoJSON layları, rayonlar, su hövzələri və koordinat təftişi.
- [[raw/karabakh_parceller_ve_kadastr_lotlari|Kadastr Parselləri Reyestri]] ([raw/karabakh_parceller_ve_kadastr_lotlari.md](raw/karabakh_parceller_ve_kadastr_lotlari.md)) — *Cadastral Parcels:* 10 model lots with coordinates, area, bonitet, pH, and ANAMA certs / 10 model lotun dəqiq koordinatları, sahəsi, torpaq boniteti, pH və ANAMA sertifikatları.
- [[raw/pentest_tehlukesizlik_hesabati|Kibertəhlükəsizlik və Pentest Hesabatı]] ([raw/pentest_tehlukesizlik_hesabati.md](raw/pentest_tehlukesizlik_hesabati.md)) — *Security Audit:* HMAC-SHA256 JWT, RBAC, and OWASP Top 10 / HMAC-SHA256 JWT, RBAC, dövlət sistemlərinin qorunması və OWASP Top 10 auditi.
- [[raw/teqdimat_video_ve_ssenari|Spiker Ssenarisi və Modul Strukturu]] ([raw/teqdimat_video_ve_ssenari.md](raw/teqdimat_video_ve_ssenari.md)) — *Presentation Script:* 2-minute walkthrough and screen map / 2 dəqiqəlik saniyəbəsaniyə layihə təqdimat mətni və ekran xəritəsi.
- [[raw/sola_ladm_verilenler_bazasi_sxemi|LADM & SOLA Verilənlər Bazası Cədvəlləri]] ([raw/sola_ladm_verilenler_bazasi_sxemi.md](raw/sola_ladm_verilenler_bazasi_sxemi.md)) — *Database Schema:* PostgreSQL `LA_Party`, `LA_RRR`, and `LA_SpatialUnit` / PostgreSQL cədvəl strukturları.

---

## 2. Entities & Institutions / Subyektlər və Obyektlər (`entities/`)

### Liberated Districts / Rayonlar (11):
- [[entities/agdam|Ağdam Rayonu]] ([entities/agdam.md](entities/agdam.md)) — *Aghdam:* Grain farming hub, Khachinchay irrigation, lot `AGD-2026-0012` (120 ha) / Düzənlik taxılçılıq mərkəzi, Xaçınçay suvarma şəbəkəsi və AGD-2026-0012 lotu (120 ha).
- [[entities/fuzuli|Füzuli Rayonu]] ([entities/fuzuli.md](entities/fuzuli.md)) — *Fuzuli:* Kondalanchay basin, agroparks, lot `FZL-2026-0045` (85 ha) / Köndələnçay hövzəsi, aqroparklar, FZL-2026-0045 lotu (85 ha) və pambıq/bağçılıq potensialı.
- [[entities/cebrayil|Cəbrayıl Rayonu]] ([entities/cebrayil.md](entities/cebrayil.md)) — *Jabrayil:* Araz plains, Khudaferin & Giz Galasi reservoirs, lot `CBR-2026-0078` (250 ha) / Arazboyu düzənliklər, Xudafərin və Qız Qalası su anbarları, CBR-2026-0078 aqroparkı (250 ha).
- [[entities/zengilan|Zəngilan Rayonu]] ([entities/zengilan.md](entities/zengilan.md)) — *Zangilan:* Smart village agrotech, Hakari valley, greenhouse lot `ZNG-2026-0102` (45 ha) / Ağıllı kənd aqrotexnikası, Həkəri vadisi və yüksək bonitetli ZNG-2026-0102 istixana lotu (45 ha).
- [[entities/qubadli|Qubadlı Rayonu]] ([entities/qubadli.md](entities/qubadli.md)) — *Gubadli:* Bargushad river basin, orchards, walnut groves, lot `QBD-2026-0033` (60 ha) / Bərgüşad çayı hövzəsi, meyvəçilik, qoz-fındıq bağları və QBD-2026-0033 lotu (60 ha).
- [[entities/lacin|Laçın Rayonu]] ([entities/lacin.md](entities/lacin.md)) — *Lachin:* Zabukh valley, intensive livestock, lot `LCN-2026-0061` (320 ha) / Zabux vadisi, intensiv heyvandarlıq və LCN-2026-0061 lotu (320 ha).
- [[entities/kelbecer|Kəlbəcər Rayonu]] ([entities/kelbecer.md](entities/kelbecer.md)) — *Kalbajar:* Upper Tartarchay, mineral springs, beekeeping, highland lot `KLB-2026-0094` (180 ha) / Tərtərçayın yuxarı axarı, mineral bulaqlar, arıçılıq və KLB-2026-0094 yaylaq lotu (180 ha).
- [[entities/shusha|Şuşa Şəhəri və Rayonu]] ([entities/shusha.md](entities/shusha.md)) — *Shusha:* Special ecological regime, organic horticulture, lot `SSA-2026-0015` (35 ha) / Xüsusi ekoloji rejim, orqanik bağçılıq və SSA-2026-0015 lotu (35 ha).
- [[entities/xocavend|Xocavənd Rayonu]] ([entities/xocavend.md](entities/xocavend.md)) — *Khojavend:* Hadrut & Tugh viticulture traditions, lot `XVD-2026-0050` (95 ha) / Hadrut və Tuğ üzümçülük ənənələri, yüksək bonitet və XVD-2026-0050 lotu (95 ha).
- [[entities/xocali|Xocalı və Xankəndi]] ([entities/xocali.md](entities/xocali.md)) — *Khojaly & Khankendi:* Regional agro-processing & logistics hub, grain lot `XCL-2026-0021` (105 ha) / Regional aqro-emal sənayesi, logistika qovşağı və XCL-2026-0021 taxılçılıq lotu (105 ha).
- [[entities/terter|Tərtər Rayonu və Suqovuşan]] ([entities/terter.md](entities/terter.md)) — *Tartar & Sugovushan:* Tartarchay & Sugovushan reservoir guaranteed irrigation belt / Tərtərçay və Suqovuşan su anbarı ilə 100% zəmanətli suvarma zolağı.

### State Agencies & Identity Gateways / Dövlət Qurumları və İdentifikasiya Şlüzləri (8):
- [[entities/ktn|Kənd Təsərrüfatı Nazirliyi]] ([entities/ktn.md](entities/ktn.md)) — *Ministry of Agriculture:* Regulator, EKTIS farmer registry, 9-agency commission chair / Tənzimləyici orqan, EKTİS fermer reyestri və 9 qurumlu komissiya sədri.
- [[entities/iqtisadiyyat_nazirliyi|İqtisadiyyat Nazirliyi]] ([entities/iqtisadiyyat_nazirliyi.md](entities/iqtisadiyyat_nazirliyi.md)) — *Ministry of Economy:* Entrepreneurship Development Fund (SIF), concessional loans, 10-year tax relief / Sahibkarlığın İnkişafı Fondu (SİF), güzəştli kreditlər və 10 illik vergi güzəştləri.
- [[entities/emdx|Əmlak Məsələləri Dövlət Xidməti]] ([entities/emdx.md](entities/emdx.md)) — *State Service on Property Issues:* State cadastre, LADM parcels, lease extracts / Dövlət kadastr uçotu, LADM parselləri və icarə çıxarışları.
- [[entities/anama|ANAMA]] ([entities/anama.md](entities/anama.md)) — *Mine Action Agency:* Demining certification and safety coordination / Minatəmizləmə sertifikatlaşdırılması və təhlükəsizlik koordinasiyası.
- [[entities/etsn|Ekologiya və Təbii Sərvətlər Nazirliyi]] ([entities/etsn.md](entities/etsn.md)) — *Ministry of Ecology:* Forest fund boundaries and environmental impact assessment / Meşə fondu sərhədləri və ekoloji təsir ekspertizası.
- [[entities/adsea|Azərbaycan Dövlət Su Ehtiyatları Agentliyi]] ([entities/adsea.md](entities/adsea.md)) — *State Water Resources Agency:* Irrigation infrastructure, canals, and water quotas / Suvarma infrastrukturu, kanallar və su kvotaları.
- [[entities/dovlet_vergi_xidmeti_avis|Dövlət Vergi Xidməti (AVİS)]] ([entities/dovlet_vergi_xidmeti_avis.md](entities/dovlet_vergi_xidmeti_avis.md)) — *State Tax Service (AVIS):* Automated tax-debt clearance & financial rating / Borcsuzluq arayışı və maliyyə reytinqinin avtomatik yoxlanması.
- [[entities/sima_ve_asan_imza|SİMA, ASAN İmza və myGov]] ([entities/sima_ve_asan_imza.md](entities/sima_ve_asan_imza.md)) — *Digital Identity:* Biometric SIMA, ASAN Imza, and myGov e-signatures / Rəqəmsal biometrik şəxsiyyət və hüquqi qüvvəyə malik elektron imza.

---

## 3. Concepts & Methodologies / Anlayışlar və Metodologiyalar (`concepts/`)

- [[concepts/torpaq_boniteti_ve_qiymetlendirme|Torpaq Boniteti]] ([concepts/torpaq_boniteti_ve_qiymetlendirme.md](concepts/torpaq_boniteti_ve_qiymetlendirme.md)) — *Soil Bonitet:* 100-point fertility scale, soil types, and lease valuation / 100 ballıq münbitlik şkalası, torpaq tipləri və icarə qiymətləndirmə mexanizmi.
- [[concepts/suvarma_ve_su_ehtiyatlari|Suvarma Şəbəkələri]] ([concepts/suvarma_ve_su_ehtiyatlari.md](concepts/suvarma_ve_su_ehtiyatlari.md)) — *Irrigation Networks:* Reservoirs (Khudaferin, Sarsang, Khachinchay) & mandatory drip/pivot / Qarabağın su anbarları və məcburi pivot/damlama tələbi.
- [[concepts/minatemizleme_tehlukesizlik_statusu|Minatəmizləmə Statusu]] ([concepts/minatemizleme_tehlukesizlik_statusu.md](concepts/minatemizleme_tehlukesizlik_statusu.md)) — *Demining Status:* `LEVEL_1_CLEARED`, `LEVEL_2_SURVEYED`, `LEVEL_3_RESTRICTED` safety levels / Təhlükəsizlik dərəcələri.
- [[concepts/ladm_iso19152|LADM ISO 19152]] ([concepts/ladm_iso19152.md](concepts/ladm_iso19152.md)) — *Cadastre Architecture:* Party, RRR, BAUnit, and SpatialUnit / Beynəlxalq kadastr arxitekturası.
- [[concepts/agro_analitika_ve_roi_skorinq|Aqronomik Analitika və ROI Skorinqi]] ([concepts/agro_analitika_ve_roi_skorinq.md](concepts/agro_analitika_ve_roi_skorinq.md)) — *Agro Analytics & Scoring:* 100-point scoring and 5-year ROI / Çoxtərəfli 100 ballıq qiymətləndirmə və 5 illik gəlirlilik analizi.
- [[concepts/sentinel2_ndvi_monitorinq|Sentinel-2 Peyk NDVI]] ([concepts/sentinel2_ndvi_monitorinq.md](concepts/sentinel2_ndvi_monitorinq.md)) — *Satellite NDVI:* Continuous vegetation monitoring via Sentinel-2 / Peyk vegetasiya indeksi ilə fasiləsiz monitorinq.
- [[concepts/kibertehlukesizlik_ve_rbac|Kibertəhlükəsizlik və RBAC]] ([concepts/kibertehlukesizlik_ve_rbac.md](concepts/kibertehlukesizlik_ve_rbac.md)) — *Cybersecurity & RBAC:* HMAC-SHA256 JWT, role hierarchy, OWASP hardening / Rol iyerarxiyası və dövlət sistemlərinin qorunması.
- [[concepts/kooperativ_klasterlesme|İnvestor-Sahibkar Klasteri]] ([concepts/kooperativ_klasterlesme.md](concepts/kooperativ_klasterlesme.md)) — *Cooperative Clustering:* Large capital + local farmer synergy (+10 bonus pts) / İri kapital və yerli fermer kooperasiyası, +10 bonus bal mexanizmi.
- [[concepts/kollegial_sesverme_9_qurum|9 Qurumun Canlı Səsverməsi]] ([concepts/kollegial_sesverme_9_qurum.md](concepts/kollegial_sesverme_9_qurum.md)) — *9-Agency Voting:* Electronic consensus algorithm across 9 state agencies / 9 dövlət orqanının elektron konsensusu və qərar alqoritmi.
- [[concepts/elektron_muraciet_ve_izleme_wizard|Elektron Müraciət Sihirbazı]] ([concepts/elektron_muraciet_ve_izleme_wizard.md](concepts/elektron_muraciet_ve_izleme_wizard.md)) — *Application Wizard:* 4-step workflow and `INV-2026-AGD-XXXX` tracking / 4-addımlı müraciət və izləmə zənciri.
- [[concepts/torpaq_icare_muqavileleri_ve_236_ferman|236 №-li Fərman və Torpaq İcarəsi]] ([concepts/torpaq_icare_muqavileleri_ve_236_ferman.md](concepts/torpaq_icare_muqavileleri_ve_236_ferman.md)) — *Decree 236 & Leases:* 10–25 year leases, 5 ha village-adjacent plots, 50 AZN fee / 10-25 illik icarə, 5 ha kəndətrafı sahə norması və 50 AZN rüsum.

---

## 4. Comparisons & Analyses / Müqayisələr və Təhlillər (`comparisons/`)

- [[comparisons/agro_rayonlar_ve_lotlar_muqayisesi|Rayonlararası Müqayisə Matrisi]] ([comparisons/agro_rayonlar_ve_lotlar_muqayisesi.md](comparisons/agro_rayonlar_ve_lotlar_muqayisesi.md)) — *District Comparison:* Side-by-side climate, water, and soil matrix / Rayonların təbii, su və torpaq şəraitinin yan-yana müqayisəsi.
- [[comparisons/bitkiler_ve_aqrar_gelirlilik_roi|Bitkilər üzrə İqtisadi Səmərəlilik]] ([comparisons/bitkiler_ve_aqrar_gelirlilik_roi.md](comparisons/bitkiler_ve_aqrar_gelirlilik_roi.md)) — *Crop ROI:* 5-year cost & profit matrix for wheat, almond, grapes, greenhouse tomato, alfalfa / 5 illik maya dəyəri və mənfəət cədvəli.
- [[comparisons/suvarma_texnologiyalari_damlama_pivot_yagis|Suvarma Texnologiyalarının Müqayisəsi]] ([comparisons/suvarma_texnologiyalari_damlama_pivot_yagis.md](comparisons/suvarma_texnologiyalari_damlama_pivot_yagis.md)) — *Irrigation Tech:* Drip vs. pivot vs. sprinkler cost & terrain efficiency / Damlama, pivot və yağışyağdırma texnologiyalarının müqayisəsi.
- [[comparisons/dovlet_qurumlari_ve_selahiyyet_bolgusu|9 Qurumun Səlahiyyət Bölgüsü]] ([comparisons/dovlet_qurumlari_ve_selahiyyet_bolgusu.md](comparisons/dovlet_qurumlari_ve_selahiyyet_bolgusu.md)) — *Agency Mandates:* Verification criteria, databases, and veto rights / Hər bir dövlət orqanının yoxlama meyarları və veto hüquqları.

---

## 5. Strategic Syntheses / Strateji Sintezlər (`synthesis/`)

- [**Bilingual Overview & Navigation Guide (EN + AZ)**](bilingual-overview.md) (`[[bilingual-overview]]`) — Complete bilingual portal & wiki guide.
- [[synthesis/karabakh_aqrar_investisiya_strategiyasi|Aqrar İnvestisiya Strategiyası]] ([synthesis/karabakh_aqrar_investisiya_strategiyasi.md](synthesis/karabakh_aqrar_investisiya_strategiyasi.md)) — *Investment Strategy:* National food security, digital land governance, sustainability / Milli ərzaq təhlükəsizliyi və dayanıqlı inkişaf baxışı.
- [[synthesis/investor_yol_xeritesi_step_by_step|İnvestor üçün Addım-Addım Yol Xəritəsi]] ([synthesis/investor_yol_xeritesi_step_by_step.md](synthesis/investor_yol_xeritesi_step_by_step.md)) — *Investor Roadmap:* Registration through tender, lease contract, and first harvest / Qeydiyyatdan müsabiqəyə və ilk məhsul yığımına qədər bələdçi.
- [[synthesis/qarabag_erzaq_tehlukesizliyi_ve_ixrac_potensiali|Ərzaq Təhlükəsizliyi və İxrac Potensialı]] ([synthesis/qarabag_erzaq_tehlukesizliyi_ve_ixrac_potensiali.md](synthesis/qarabag_erzaq_tehlukesizliyi_ve_ixrac_potensiali.md)) — *Food Security & Exports:* Wheat balance, pedigree livestock, high-value exports / Ərzaqlıq buğda balansı, damazlıq heyvandarlıq və ixracat.
