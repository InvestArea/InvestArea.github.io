---
title: "InvestArea.github.io Wiki Schema & Maintenance Rules (wiki/AGENTS.md)"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, github-pages, agrotech, gis, karabakh, ladm, ektis]
created: 2026-10-27
updated: 2026-12-20
---

# Bilik Bazası — Sxem və İdarəetmə Qaydaları (`wiki/AGENTS.md`)

> 🇬🇧 **English** | 🇦🇿 **Azərbaycan dili**  
> Ekosistem: InvestArea.github.io — Qarabağ və Şərqi Zəngəzur Rəqəmsal Aqrar İnvestisiya Veb-Portalı (`https://investarea.github.io`)  
> Baza Yolu: `wiki/` | Kök Sxemlər: [`../AGENTS.md`](../AGENTS.md) · [`../CLAUDE.md`](../CLAUDE.md) | Kataloq: [`index.md`](index.md)  
> Standartlar: Obsidian uyğunluğu (`[Label](relative/path.md)` + `[[wikilinks]]`), YAML Frontmatter, Strukturlaşdırılmış İkidilli (EN + AZ) Markdown Sənədləri.

---

## 🇦🇿 Azərbaycan dili — Əsas Konsepsiya, Qovluq Strukturu və Əməliyyatlar

Bilik bazası layihənin bütün texniki, hüquqi və aqronomik sənədlərini mərkəzləşdirilmiş və əlaqələndirilmiş şəkildə saxlayan davamlı məlumat ekosistemidir:
1. Davamlı Məlumat Arxitekturası: Hər yeni rəsmi mənbə və qanunvericilik aktı daxil edildikdə baza sintez olunur, subyekt və anlayış səhifələri yenilənir, çarpaz əlaqələr (`[[wikilinks]]` və nisbi markdown keçidləri) qurulur və normativ ziddiyyətlər qeyd olunur.
2. Strukturlaşdırılmış Əməkdaşlıq:
   - Mütəxəssis / Auditor: İlkin mənbələri təyin edir, analitik sorğuları formalaşdırır və sistemin fəaliyyətini nəzarətdə saxlayır.
   - Analitik Alqoritm və Skriptlər: Sənədlərin təhlili, çarpaz indekslənməsi, qraf əlaqələrinin qurulması və məlumatların tamlığının yoxlanılması əməliyyatlarını həyata keçirir (`wiki/tools/search.py`, `wiki/tools/lint.py`).
3. Qraf və Məlumat İnteqrasiyası: Bütün səhifələr qraf analizi (Graph View), strukturlaşdırılmış məlumat sorğuları (Dataview) və axtarış sistemləri ilə tam uyğundur.

### Qovluq Strukturu

```text
wiki/
├── AGENTS.md              # İdarəetmə qaydaları və standartlar (Sxem)
├── index.md               # Bütün mövzuların və səhifələrin ikidilli məzmun kataloqu
├── overview.md            # 3-qatlı Karpathy LLM Wiki arxitektura icmalı
├── bilingual-overview.md  # İngilis + Azərbaycan tam sintez və naviqasiya bələdçisi
├── log.md                 # Xronoloji əməliyyat jurnalı (Ingest, Query, Lint)
├── raw/                   # Xammal ilkin sənədlər və raw/README.md kataloqu
├── entities/              # Subyektlər: Rayonlar (11), dövlət qurumları və şlüzlər (8)
├── concepts/              # Əsas anlayışlar: Bonitet, LADM, suvarma, ANAMA, NDVI, RBAC
├── comparisons/           # Yan-yana müqayisələr və parametrik analizlər
├── synthesis/             # Dərin strateji təhlillər və yekun hesabatlar
└── tools/                 # search.py və lint.py bütövlük alətləri
```

### Səhifə Standartları və Formatı

```yaml
---
title: "Səhifənin Adı"
repo: "InvestArea/InvestArea.github.io"
organization: "InvestArea"
type: index | overview | entity | concept | comparison | synthesis | raw-index | log | schema
languages: [en, az]
tags: [llm-wiki, agrotech, gis, karabakh, ladm, ektis]
created: 2026-12-20
updated: 2026-12-20
status: verified | draft | in-review
sources: ["[[raw/source_file]]"]
---
```

### Əlaqələndirmə və Əməliyyatlar
- Çox-repo Təşkilat vault-ları üçün nisbi markdown keçidlərindən `[Label](relative/path.md)` istifadə edin; `wiki/tools/lint.py` uyğunluğu üçün mövcud `[[sehife_adi]]` keçidlərini qoruyun.
- **Ingest / Query / Lint:** Bütün əməliyyatları [`raw/README.md`](raw/README.md), [`index.md`](index.md) və [`log.md`](log.md) üzərindən izləyin və `python3 wiki/tools/lint.py` ilə yoxlayın.

---

## 🇬🇧 English — Bilingual Schema & Operations Summary

This file (`wiki/AGENTS.md`) complements [`../AGENTS.md`](../AGENTS.md) and [`../CLAUDE.md`](../CLAUDE.md) under the **3-Layer Karpathy LLM Wiki** architecture:

- **Layer 1 (Raw Sources):** Immutable reference notes under [`raw/README.md`](raw/README.md) plus portal HTML/JS/CSS, GeoJSON/QGIS, and SQL files at repository root.
- **Layer 2 (The Wiki):** [`index.md`](index.md), [`overview.md`](overview.md), [`bilingual-overview.md`](bilingual-overview.md), [`log.md`](log.md), and domain subdirectories (`entities/`, `concepts/`, `comparisons/`, `synthesis/`).
- **Layer 3 (The Schema):** [`../AGENTS.md`](../AGENTS.md), [`../CLAUDE.md`](../CLAUDE.md), and [`wiki/AGENTS.md`](AGENTS.md).

### Bilingual & Preservation Rules

1. Every new or updated navigation/schema/overview page includes full **English (🇬🇧)** and **Azerbaijani (🇦🇿)** content.
2. Never delete or overwrite existing domain pages or live GitHub Pages portal files.
3. Validate link & frontmatter integrity with `python3 wiki/tools/lint.py`.
