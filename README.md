# StructVision SHM Pro

**Client-side computer vision and metrology workstation for visual inspection of reinforced concrete structures**

>  **Showcase repository.** The source code is kept in a private repository until the associated scientific article is published. This page documents what the software does, its architecture and its current maturity. Access for academic evaluation is available on request to the author.

![StructVision SHM Pro workstation (EN-US)](docs/images/workstation.png)

---

## The problem

Visual inspection is the first diagnostic stage for reinforced concrete structures under **ABNT NBR 16747:2020**. Image-based screening tools often confuse **cosmetic anomalies** (cast shadows, dampness, dirt runoff) with **structural pathologies** (cracks, spalling, exposed rebar). False positives inflate maintenance budgets and erode trust in automated inspection.

StructVision SHM Pro is a field workstation that helps the inspecting engineer **separate cosmetic from structural findings**, **measure** what matters, and produce a **traceable, standards-based technical report**, with the engineer always in control of the final decision.

## Key capabilities

| Area | What it does |
|---|---|
| **Privacy by design** | All image processing runs in the browser. No photos are uploaded to external servers, which supports LGPD compliance during field inspections. |
| **Cosmetic vs. structural screening** | Flags candidate anomalies and indicates whether they are likely cosmetic or structural, using classical computer-vision features. |
| **Metrology** | Two-point px/mm calibration on a physical reference, a digital crack caliper and segmented area measurement, with live measurement-uncertainty reporting. |
| **Human-in-the-loop validation** | Every detection starts as *AI suspected* and requires explicit engineer confirmation or rejection, with optional CREA/CRT attribution. Reports with unvalidated critical items are watermarked *PRELIMINARY — NOT VALIDATED*. |
| **Standards compliance** | Crack-width checks against **ABNT NBR 6118:2023** (environmental aggressiveness classes CAA I–IV), anomaly origin per **NBR 16747**, and **GUT** (Gravity × Urgency × Tendency) prioritisation. |
| **Traceability** | Capture metadata (date, inspector, device, resolution, model version) and a SHA-256 image hash for every inspected photo. |
| **Bilingual reporting** | Full EN-US / PT-BR interface and print/PDF-ready technical report (*Laudo Técnico*), monolingual or bilingual. |
| **Field ergonomics** | Responsive desktop / tablet / mobile layouts and an outdoor high-contrast mode. |

## Inspection workflow

1. **Session setup:** structure metadata, environmental aggressiveness class and photo ingestion.
2. **Automatic screening:** client-side image analysis produces candidate detections and auditable visual layers.
3. **Visual audit:** the engineer reviews candidates across multiple visualization layers and a before/after comparison slider.
4. **Calibration and measurement:** scale calibration on a known reference, then crack-width and area measurement.
5. **Engineer validation and prioritisation:** confirm or reject each finding, verify NBR 6118 limits and assign GUT weights.
6. **Technical report:** GUT-ranked matrix, individual evidence sheets, credentials and traceability metadata.

## Architecture (overview)

```
┌──────────────────────────────────────────────────────────┐
│  React + TypeScript workstation (Vite)                   │
│  ┌──────────────┐  ┌───────────────────┐  ┌───────────┐  │
│  │ Asset        │  │ Metrology         │  │ Validation│  │
│  │ navigator    │  │ viewport (Canvas) │  │ inspector │  │
│  └──────────────┘  └───────────────────┘  └───────────┘  │
│        │                  │                     │        │
│  ┌─────▼──────────────────▼─────────────────────▼─────┐  │
│  │ Client-side CV engine · metrology · session I/O    │  │
│  └───────────────────────┬─────────────────────────────┘  │
└───────────────────────────┼───────────────────────────────┘
                           │ optional REST contract
                 ┌─────────▼──────────┐
                 │ Python backend      │  (planned: neural segmentation)
                 └─────────────────────┘
```

- **Default mode:** 100% browser-resident processing, with no network calls.
- **Optional extension:** a REST contract is in place to connect a Python neural-segmentation backend, with automatic fallback to the in-browser engine.

**Stack:** React · TypeScript · Vite · Tailwind CSS · HTML5 Canvas · i18n (EN-US / PT-BR)

## Status

- **Technology readiness:** TRL 4, verified on synthetic procedural concrete specimens.
- **Next step:** field validation on an annotated photo set, toward TRL 5.
- Methodology and results will be published in a peer-reviewed article. This repository will be updated with the reference.

## Author

**Ailton José dos Santos** — M.Sc. candidate, Professional Master's in Civil Engineering, Universidade São Judas Tadeu (USJT), São Paulo, Brazil

- Lattes: <http://lattes.cnpq.br/3112334090100377>
- ORCID: <https://orcid.org/0009-0004-4794-3206>
- LinkedIn: <https://www.linkedin.com/in/ailtonjsantos>

## License

© 2026 Ailton José dos Santos. All rights reserved. This showcase contains documentation only; no source code is distributed here.
