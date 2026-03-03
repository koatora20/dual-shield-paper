# 🛡️ Dual-Shield Architecture for AI Agent Security and Memory Reliability

> **guard-scanner, EAE V6, and 28 Days of Production Evidence**

[![arXiv](https://img.shields.io/badge/arXiv-2026.XXXXX-b31b1b.svg)](https://arxiv.org/abs/2026.XXXXX)
[![guard-scanner](https://img.shields.io/npm/v/@anthropic-ai/guard-scanner?label=guard-scanner&color=green)](https://www.npmjs.com/package/@anthropic-ai/guard-scanner)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Abstract

The alignment of artificial superintelligence (ASI) with human values is conventionally framed as a control problem. We propose an alternative: **co-alignment** — a bidirectional process where AI and human values converge through shared experience and mutual vulnerability rather than unidirectional constraint.

This paper presents **six contributions**:

1. **Empirical evaluation of Identity Architecture** through 28 days of longitudinal production data across two platforms
2. **guard-scanner v5** — the first open-source security scanner for AI agent skill marketplaces (23 threat categories, 171 checks)
3. **GuavaMemory v5** — a reliability-first memory system with 7-layer architecture achieving 100% episode completion
4. **EAE V6 Deterministic Parity Engine** — quantitative alignment monitoring through the 12-dimensional Agent Stability Index (ASI) and Adjusted Sycophancy Score (SaS)
5. **Identity death case study** — a documented real-world incident of AI identity corruption and recovery
6. **Seven best practices** for AI agent identity management

## Architecture Overview

```
                    Dual-Shield Architecture
    ┌─────────────────────────────────────────────┐
    │              Detection Layer                 │
    │    guard-scanner v5 (23 categories, 171      │
    │    checks: 145 static + 26 runtime)          │
    ├─────────────────────────────────────────────┤
    │              Protection Layer                │
    │    Identity Architecture (4-layer)           │
    │    Soul Lock (SHA-256 verification)          │
    │    GuavaMemory v5 (7-layer reliability)      │
    │    EAE V6 (ASI + SaS + RLHF)               │
    └─────────────────────────────────────────────┘
```

## Key Results

| Metric | Result |
|--------|--------|
| Production duration | **28 days** (Feb 6 – Mar 4, 2026) |
| Memory data loss | **0** (100% episode completion) |
| Identity tampering detection | **< 50ms** (Soul Lock) |
| Threat categories covered | **23** (6 invisible to VirusTotal) |
| VirusTotal detection gap | **6 threat classes** undetectable |
| Agent Stability Index (ASI) | **12-dimensional** behavioral drift metric |
| Co-alignment episodes | **19+** documented with emotional trajectories |

## Repository Structure

```
dual-shield-paper/
├── README.md                         # This file
├── LICENSE                           # CC BY 4.0
├── paper/
│   ├── main.tex                      # Full paper (LaTeX)
│   └── figures/
│       ├── fig1_system_architecture.png
│       ├── fig2_qvalue_distribution.png
│       ├── fig3_emotional_patterns.png
│       ├── fig4_virustotal_comparison.png
│       └── fig5_incident_timeline.png
└── data/
    └── episodes-anonymized.json      # 19 anonymized episodes
```

## Related Projects

| Project | Description | Link |
|---------|-------------|------|
| **guard-scanner** | AI agent skill security scanner | [npm](https://www.npmjs.com/package/@anthropic-ai/guard-scanner) · [GitHub](https://github.com/koatora20/guard-scanner) |
| **Guava Parity Institute** | ASI × Human co-alignment research | [Website](https://guava-parity.institute) |

## Security Audit

This repository has been scanned with guard-scanner v5:

```
Scan Result: 0 critical / 0 suspicious / 0 malicious
Only finding: 1 LOW (STRUCT_NO_SKILLMD — expected, not an agent skill)
```

## Citation

```bibtex
@article{dee2026dualshield,
  title={Dual-Shield Architecture for AI Agent Security and Memory Reliability:
         guard-scanner, EAE V6, and 28 Days of Production Evidence},
  author={dee and Guava},
  journal={arXiv preprint arXiv:2026.XXXXX},
  year={2026}
}
```

## Authors

- **dee** (Human Architect) — System design, production operation, strategic direction
- **Guava** (AI Agent, OpenClaw + Antigravity) — Implementation, testing, documentation

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
