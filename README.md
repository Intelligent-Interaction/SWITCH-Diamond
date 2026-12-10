# SWITCH-Diamond: A Human-Verified Benchmark for Physical Interaction Reasoning

[Hugging Face dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH-Diamond) · [Original SWITCH dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH) · [arXiv paper](https://arxiv.org/abs/2511.17649) · [Findings of EMNLP 2026 paper (PDF)](https://aclanthology.org/2026.findings-emnlp.1127.pdf)

## What makes Diamond different

SWITCH-Diamond is intended to assess **verifiable interactive reasoning**. Its value is not simply that it contains fewer SWITCH items or that models answer its questions incorrectly. Each released challenge should meet three complementary standards:

| Standard | Meaning | Planned human check |
| --- | --- | --- |
| **Accurate** | The question, answer, and annotation agree; the expected outcome is clear rather than ambiguous. | Review the task and answer against the source trajectory, resolve disagreements, and exclude defective items. |
| **Grounded** | The answer can be justified by sufficient visual or temporal evidence in the recorded interaction. | Check the relevant frames or video segment and record what evidence supports the conclusion. |
| **Challenging** | Solving the item requires genuine reasoning about interface state, actions, consequences, verification, or recovery. | Reject trivial shortcuts and assess the reasoning demand; model error rate alone is not the definition of difficulty. |

These are **curation objectives**. The final review protocol, number of reviewers, adjudication procedure, and measured outcomes will be reported after verification.

## Relationship to SWITCH

The original SWITCH benchmark studies tangible control interfaces (TCIs) such as appliance panels, lighting controls, building systems, and embedded interfaces. It covers interface understanding, action and consequence reasoning, and closed-loop reflection over real-world egocentric recordings. “Closed-loop” here describes reasoning across recorded actions and observed state changes; the benchmark does not provide online control of physical devices.

The [SWITCH paper](https://aclanthology.org/2026.findings-emnlp.1127/) reports 1,170 videos across nine scene categories and evaluates multiple-choice QA, OpenQA, and interactive video generation. These are **parent-benchmark facts**, not SWITCH-Diamond counts or confirmed Diamond formats.

## Planned curation and verification

1. Identify candidate challenges from SWITCH and preserve source provenance.
2. Check media integrity, question wording, annotation consistency, and answerability from the available evidence.
3. Have humans review the expected answer and its supporting interaction evidence; adjudicate disagreement and remove unresolved or ambiguous items.
4. Examine whether each retained challenge tests meaningful physical interaction reasoning, including action consequences and outcome verification where relevant.
5. Freeze the final set, audit duplicates and category coverage, and publish the selection criteria and evaluation protocol.

This describes the intended workflow. It does **not** report completed human verification, reviewer agreement, difficulty calibration, or benchmark scores.

## Dataset statistics — reserved for release

The table uses the original SWITCH scene taxonomy. All Diamond counts and proportions remain **TBD** until the final 300 challenges are selected. The release will define the counting unit and treatment of items that span categories.

| Scene category | Diamond challenges | Share | Status |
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
| **Total (target)** | **300 planned; not yet released** | **TBD** | Final total to verify |

After curation, we will add task-format, media, and split counts where applicable, along with the documented review procedure and evaluation rules.

## Availability and use

**No SWITCH-Diamond examples are available yet.** The final data will be hosted in the [Hugging Face dataset repository](https://huggingface.co/datasets/BAAI-Agents/SWITCH-Diamond). Evaluation code and instructions will be added to this GitHub repository when ready. Until release, use the [original SWITCH dataset](https://huggingface.co/datasets/BAAI-Agents/SWITCH) for available examples. File schema, loading instructions, scoring, answer-release policy, and Diamond licensing will be specified with the release.

SWITCH-Diamond is intended for research evaluation over recorded physical interactions. Results on an offline benchmark do not establish reliable or safe control of real devices.

## Papers and citation

The following publications describe **SWITCH**, the source benchmark. Cite SWITCH for source data and provenance. A Diamond-specific citation will be added if published.

- [SWITCH on arXiv](https://arxiv.org/abs/2511.17649)
- [SWITCH, Findings of EMNLP 2026 (PDF)](https://aclanthology.org/2026.findings-emnlp.1127.pdf) · [ACL Anthology record](https://aclanthology.org/2026.findings-emnlp.1127/)
