# SWITCH-Diamond: 300 Carefully Curated Challenges for Physical Interaction Intelligence

**Status: curation in progress.** This GitHub project documents the planned release of a carefully selected **300-challenge** subset of [SWITCH](https://huggingface.co/datasets/BAAI-Agents/SWITCH). The 300 examples have **not** been selected or uploaded yet. This README describes the planned release, not a completed dataset.

[SWITCH-Diamond dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH-Diamond) · [Original SWITCH dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH) · [ICLR LLA Workshop](https://arxiv.org/abs/2511.17649) · [Findings of EMNLP 2026 paper (PDF)](https://aclanthology.org/2026.findings-emnlp.1127.pdf)

## Dataset summary

SWITCH-Diamond is planned as a compact, high-quality evaluation set for physical interaction intelligence, curated from the original SWITCH benchmark. SWITCH studies reasoning about tangible control interfaces (TCIs), including appliance panels, lighting controls, building systems, and embedded interfaces. Its recorded real-world egocentric trajectories support questions about interface state, action choice, state transitions, outcome verification, and recovery after mistakes. SWITCH is an **offline diagnostic benchmark**: models reason over recorded evidence rather than controlling devices online.

The original SWITCH paper describes 1,170 interaction videos across nine functional scene categories and three settings: multiple-choice QA, OpenQA, and interactive video generation. These are **parent-benchmark properties**, not SWITCH-Diamond release statistics. The final Diamond task formats, file schema, and evaluation protocol will be documented after curation.

## Planned curation

The maintainers will select 300 high-quality challenges from SWITCH. Planned review dimensions include clear wording, sufficient visual and temporal evidence, unambiguous expected outcomes, annotation consistency, coverage of interaction capabilities, and duplicate or defective-media checks. These are intended review dimensions, not a claim that selection or independent validation is complete. Final inclusion rules, source identifiers, review procedure, and any answer-release policy will be published with the data.

## Category statistics — to be completed after selection

The rows follow the **original SWITCH scene taxonomy**. Every count is deliberately left open until the 300 examples are finalized. The release will define the challenge counting unit and any multi-category counting rules.

| Original SWITCH scene category | Diamond challenges | Share of Diamond | Notes |
| --- | ---: | ---: | --- |
| Light | TBD | TBD | Pending curation |
| Sanitaryware / Bathroom | TBD | TBD | Pending curation |
| Beverages / Drink | TBD | TBD | Pending curation |
| Cleaning | TBD | TBD | Pending curation |
| Building | TBD | TBD | Pending curation |
| Ecosystem / Environment | TBD | TBD | Pending curation |
| Kitchen | TBD | TBD | Pending curation |
| Furniture | TBD | TBD | Pending curation |
| Office | TBD | TBD | Pending curation |
| **Total (target)** | **300 planned; not yet released** | **TBD** | Final count to verify |

Task-format counts, media counts, and splits, if applicable, will also be added after curation.

## Access, use, and limitations

**No SWITCH-Diamond data files or evaluation code are available yet.** Once selection is complete, curated files will be published on Hugging Face; schema, media-path rules, loading examples, and evaluation details will be documented here. Until then, use the [original SWITCH dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH) for available data and consult the [SWITCH-Diamond dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH-Diamond) for release status.

This set is intended for research evaluation over recorded physical-interface interactions. Offline benchmark results do not establish safe or reliable control of real devices. The Diamond release license and any access or answer-key policy will be stated when the files are published.

## Papers and citation

These papers describe the **original SWITCH benchmark**. Cite SWITCH when using the source benchmark or describing the provenance of Diamond examples. A Diamond-specific citation will be added if one becomes available.

- [SWITCH on arXiv](https://arxiv.org/abs/2511.17649)
- [SWITCH, Findings of EMNLP 2026 (PDF)](https://aclanthology.org/2026.findings-emnlp.1127.pdf) · [ACL Anthology record](https://aclanthology.org/2026.findings-emnlp.1127/)
