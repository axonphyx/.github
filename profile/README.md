![AXONPHYX Banner](https://raw.githubusercontent.com/axonphyx/.github/main/profile/axonphyx-banner.png)

# AXONPHYX

**High-speed 3D nonlinear thermomechanical screening with weak PDE residual verification and ASME V&V 40 conformal uncertainty bounds.**

AXONPHYX pairs neural operators with quadratic tetrahedral (`C3D10`) finite element multigrid projection, explicit out-of-domain guardrails (`VERIFICATION_REQUIRED`), and bidirectional CalculiX / Abaqus / LS-DYNA interoperability — running 100% air-gapped on an 8 GB workstation GPU (`< 1.4 GiB` peak VRAM).

---

## Core Engineering Pillars

- **3D Nonlinear Coupled Mechanics:** Elastoplasticity (Voce & Chaboche kinematic hardening), frictional Mortar contact (δ<sub>fit</sub>, μ, micro-slip s<sub>slip</sub>), transient Robin heat conduction, ductile damage (D ∈ [0, 0.995]), and NASGRO fracture criteria (K<sub>I</sub> / K<sub>Ic</sub>, ΔK<sub>app</sub> vs. ΔK<sub>th</sub>(R)).
- **Credibility & UQ Guardrails (ASME V&V 40):** Every solve enforces R<sub>PDE</sub> ≤ 0.05 and produces physically clamped 95% conformal prediction intervals (ŷ ± q<sub>95%</sub>, evaluated on a held-out split `n = 50`). Out-of-domain assemblies trigger explicit diagnostics instead of silent extrapolation.
- **Closed-Loop Active Learning (OOD → Reference FEA → LoRA):** Out-of-domain cases can automatically dispatch an independent CalculiX / `code_aster` reference solve followed by continuous low-rank (LoRA) adapter updates, strictly excluded from the held-out conformal calibration split (`n = 50`).
- **Verifiable CAE Interoperability:** Standard `.inp` (CalculiX / Abaqus) and `.k` (LS-DYNA) decks with `C3D10` node ordering, facial `*SURFACE` / `*DSLOAD` / `*FILM` cards, and coupled thermal-displacement steps verified directly in CalculiX 2.21 (`EXIT = 0`, zero errors/warnings).

---

## Public Benchmark Showcase

Explore the SHA-256 verified benchmark decks, live `1920×1080` cockpit captures, measured workstation timings, and ASME V&V 40 audit certificates in **[axonphyx/axonphyx](https://github.com/axonphyx/axonphyx)**:

| Benchmark | Mesh (`C3D10`) | Key Verified Outputs | Independent `ccx 2.21` |
| :--- | :---: | :--- | :---: |
| **[01 — Orthopedic Hip Stem Morse Taper (`Ti-6Al-4V`)](https://github.com/axonphyx/axonphyx/tree/main/demos/01_medical_hip_morse_taper)** | `12,304` nodes / `7,073` elems | R<sub>PDE,max</sub> = `0.0112`, σ<sub>vm,max</sub> = `148.6 MPa`, p<sub>c</sub> = `181.3 MPa`, s<sub>slip</sub> = `49.7 µm`, ΔK<sub>app</sub> / ΔK<sub>th</sub> = `10.33 / 2.85 MPa√m` | `2.55 s` (`EXIT = 0`) |
| **[02 — Direct-to-Chip Liquid Cooling Manifold (`316L`)](https://github.com/axonphyx/axonphyx/tree/main/demos/02_datacenter_liquid_manifold)** | `14,945` nodes / `7,903` elems | R<sub>PDE,max</sub> = `0.0147`, T<sub>max</sub> = `354.3 K` (t = 4.0 s), σ<sub>vm,max</sub> = `158.0 MPa`, p<sub>c,95%</sub><sup>−</sup> = `40.08 MPa ≥ 35.0 MPa` (**SEALED**) | `47.77 s` (`EXIT = 0`) |

- Full methodology, execution times, and workstation telemetry: **[AUDIT_BENCHMARKS.md](https://github.com/axonphyx/axonphyx/blob/main/demos/AUDIT_BENCHMARKS.md)**
- Independent verification script (Python stdlib only): `python3 scripts/verify_benchmarks.py` in **[axonphyx/axonphyx](https://github.com/axonphyx/axonphyx)**
