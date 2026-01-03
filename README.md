# Hybrid Machine Learning–Deep Learning Architectures: A Systematic Review

[![DOI](https://img.shields.io/badge/OSF-10.17605%2FOSF.IO%2FM374Y-blue)](https://doi.org/10.17605/OSF.IO/M374Y)
[![Zenodo](https://img.shields.io/badge/Zenodo-Archive-blue)](https://zenodo.org/badge/latestdoi/XXXXXXX)
<!-- Replace XXXXXXX with actual Zenodo record ID after first release -->
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PRISMA](https://img.shields.io/badge/PRISMA-2020-green)](http://www.prisma-statement.org/)

## Overview

This repository contains supplementary materials, data, and code for the systematic review:

> **Solarin SA, Ayeni OO, Sakpere W.** Hybrid Machine Learning–Deep Learning Architectures: A Systematic Review of Integration Strategies, Performance Trade-offs, and Application Domains. *Artificial Intelligence for Engineering* (Under Review). 2025.

## Abstract

Hybrid architectures integrating traditional machine learning with deep learning represent an emerging artificial intelligence paradigm, yet no systematic cross-domain synthesis exists to guide evidence-based architecture selection. This systematic review classifies integration strategies, quantifies performance trade-offs, maps application domains, and assesses methodological quality using PROBAST-aligned criteria with artificial intelligence extensions. Following PRISMA 2020 guidelines, we searched six databases (January 2018–November 2025), screening 500 records with two independent reviewers (κ = 0.83). From **457 included studies**, five integration types emerged:

| Type | Description | Prevalence | Median Gain |
|------|-------------|------------|-------------|
| **A** | DL Feature Extraction + ML Classification | 38.9% | 5.8% |
| **B** | ML Preprocessing + DL Processing | 22.1% | 4.9% |
| **C** | Parallel Ensemble | 19.3% | 5.4% |
| **D** | Iterative/Bidirectional | 12.5% | 4.2% |
| **E** | Knowledge Distillation | 7.2% | 4.8% |

**Key findings:** Healthcare dominated (38.7%). Hybrid architectures demonstrated **median 5.3% performance improvement** (IQR: 3.4–8.1%) over standalone baselines. Critical gaps emerged: external validation was rare (13%), code availability limited (35%), and fairness evaluation absent (0%).

## Repository Structure

```
BamboSolarin/
├── README.md                          # This file
├── LICENSE                            # CC BY 4.0 License
├── CITATION.cff                       # Citation file
│
├── supplementary_materials/           # Supplementary documents (S1-S7)
│   ├── S1_Database_Search_Strategies.md
│   ├── S2_Data_Extraction_Form.md
│   ├── S3_PRISMA_2020_Checklist.md
│   ├── S4_PRISMA_Flow_Diagram.png
│   ├── S4_PRISMA_Flow_Diagram.pdf
│   ├── S5_PROBAST_AI_Framework.md
│   ├── S6_Architecture_Classification_Codebook.md
│   └── S7_Evidence_Tables.md
│
├── figures/                           # High-resolution figures
│   ├── Figure_1_PRISMA.png
│   ├── Figure_1_PRISMA.pdf
│   ├── Figure_2_Taxonomy.png
│   ├── Figure_2_Taxonomy.pdf
│   ├── Figure_3_Domain_Temporal_Trends.png
│   ├── Figure_3_Domain_Temporal_Trends.pdf
│   ├── Figure_4_Performance.png
│   └── Figure_4_Performance.pdf
│
├── data/                              # Extracted data
│   ├── extracted_data.csv             # Complete extraction results
│   ├── quality_assessment.csv         # PROBAST+AI ratings
│   └── data_dictionary.md             # Variable definitions
│
└── docs/                              # Additional documentation
    ├── protocol.md                    # Study protocol
    └── changelog.md                   # Version history
```

## Supplementary Materials

| File | Description |
|------|-------------|
| **S1** | Complete search strategies for all six databases (IEEE Xplore, Scopus, Web of Science, ACM Digital Library, PubMed, arXiv) |
| **S2** | Data extraction form template (18-item standardised form) |
| **S3** | PRISMA 2020 checklist (completed) |
| **S4** | PRISMA flow diagram (high-resolution PNG and PDF) |
| **S5** | PROBAST-aligned quality assessment framework with AI extensions |
| **S6** | Architecture classification codebook (Types A–E with decision rules) |
| **S7** | Narrative synthesis evidence tables by integration type |

## Key Statistics

| Metric | Value |
|--------|-------|
| Total studies included | 457 |
| Records screened | 500 |
| Inter-rater reliability (κ) | 0.83 |
| Median performance improvement | 5.3% (IQR: 3.4–8.1%) |
| Studies with external validation | 13% |
| Studies with code availability | 35% |
| Studies with fairness evaluation | 0% |

## Domain Distribution

| Domain | Studies | Percentage |
|--------|---------|------------|
| Healthcare | 177 | 38.7% |
| Computer Vision | 111 | 24.3% |
| IoT/Edge Computing | 68 | 14.9% |
| Natural Language Processing | 45 | 9.8% |
| Finance | 31 | 6.8% |
| Cybersecurity | 18 | 3.9% |
| Manufacturing | 5 | 1.1% |
| Energy | 2 | 0.4% |

## Registration

This systematic review is registered with OSF Registries:

**DOI:** [10.17605/OSF.IO/M374Y](https://doi.org/10.17605/OSF.IO/M374Y)

## Authors

- **Shamsideen Adebambo Solarin** *(Corresponding Author)*  
  Department of Computer Science, Lead City University, Ibadan, Nigeria  
  Email: zugulu1422@gmail.com  
  ORCID: [0009-0000-4979-7012](https://orcid.org/0009-0000-4979-7012)

- **Oluwapelumi Oreloluwa Ayeni**  
  Department of Computer Science, Lead City University, Ibadan, Nigeria

- **Wilson Sakpere**  
  Department of Computer Science, Lead City University, Ibadan, Nigeria  
  ORCID: [0000-0003-2429-8924](https://orcid.org/0000-0003-2429-8924)

## Citation

If you use these materials, please cite:

```bibtex
@article{solarin2025hybrid,
  title={Hybrid Machine Learning--Deep Learning Architectures: A Systematic Review of Integration Strategies, Performance Trade-offs, and Application Domains},
  author={Solarin, Shamsideen Adebambo and Ayeni, Oluwapelumi Oreloluwa and Sakpere, Wilson},
  journal={Artificial Intelligence for Engineering},
  year={2025},
  note={Under Review},
  doi={10.17605/OSF.IO/M374Y}
}
```

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

You are free to:
- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material for any purpose, even commercially

Under the following terms:
- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made.

## Data Preservation

**Long-Term Archiving:** This repository is permanently archived in [Zenodo](https://zenodo.org), ensuring long-term preservation through CERN's infrastructure. Each release receives a unique DOI for permanent citation.

| Archive | DOI | Purpose |
|---------|-----|---------|
| **OSF Registries** | [10.17605/OSF.IO/M374Y](https://doi.org/10.17605/OSF.IO/M374Y) | Protocol registration |
| **Zenodo** | [To be assigned] | Data/code archive |
| **Software Heritage** | Automatic | Source code preservation |

**Preservation Commitment:** The GitHub repository will be maintained for a minimum of 10 years. The Zenodo archive provides permanent preservation backed by CERN's infrastructure, with automatic mirroring to Software Heritage for additional redundancy.

## AI Tools Disclosure

In accordance with Wiley's AI disclosure policy, we declare that AI-assisted tools were used during this research:

- **Elicit** — Systematic review screening assistance
- **Claude (Anthropic)** — Manuscript synthesis and formatting assistance

All AI-generated content was independently verified by human reviewers, and the authors take full responsibility for the accuracy and integrity of all materials. AI tools were not used for data analysis, interpretation, or generation of research conclusions.

## Acknowledgements

The authors acknowledge the support of Lead City University's Department of Computer Science.

## Contact

For questions or correspondence regarding this systematic review:

**Shamsideen Adebambo Solarin**  
Email: zugulu1422@gmail.com  
GitHub: [@zugulu1422-maker](https://github.com/zugulu1422-maker)

---

*Last updated: 31 December 2025*
