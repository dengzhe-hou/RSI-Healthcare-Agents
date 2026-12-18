# A Survey on Recursive Self-Improvement in Healthcare AI Agents

[Read survey](https://www.alphaxiv.org/abs/2611.recursive-self-improvement-healthcare-agents) · [Preprints.org v2](https://www.preprints.org/manuscript/202605.1547/v2) · [Project homepage](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/) · [Explore the map](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/) · [85 mapped studies](PAPERS.md) · [All 136 references](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/references/) · [Evidence & templates](resources/) · [BibTeX](CITATION.bib)

A paper collection and evidence companion for healthcare agent self-improvement. Follow a study from its update mechanism to its controls, independent tests, original sources and discussion in the survey.

[![Tour of the connected paper map](assets/map-tour.gif)](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/)

The map contains **85 studies** from the fixed **4 November 2026** evidence snapshot. Lines connect papers cited in the same review paragraph. Select a paper for its mechanism overview, survey excerpts and source-linked evidence record. Search and filters also work in the paper index on small screens.

The [complete bibliography](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/references/) lists all **136 references** cited in the revised manuscript, in citation order. Search titles, authors, years and venues, filter the 83 manuscript references with evidence records, and download the complete [BibTeX](references/references.bib). The network remains an 85-study evidence map.

**Contents** · [Updates](#updates) · [What changes?](#what-changes) · [Start here](#start-here) · [Paper collection](#paper-collection) · [Data and templates](#data-and-templates) · [Rebuild](#rebuild-the-website) · [Contribute](#contribute) · [Citation](#citation)

## Updates

- **17 November 2026**. [Preprints.org v2](https://www.preprints.org/manuscript/202605.1547/v2) is now public. The revised survey is also available on alphaXiv. The fixed evidence release remains v0.3.2.

- **16 November 2026**. The revised survey is now available on [alphaXiv](https://www.alphaxiv.org/abs/2611.recursive-self-improvement-healthcare-agents) and has been submitted to Meta-Radiology. The fixed 85-study evidence release remains v0.3.2.
- **12 November 2026**. Added a connected paper map, manuscript-section browsing, a six-study reading guide and this categorized collection. The evidence release remains v0.3.2.
- **4 November 2026**. Unified search cutoff across arXiv, PubMed, Europe PMC and OpenAlex.

## What changes?

Persistent memory retains selected experience for later encounters. Reusable skills change the action sequences an agent can draw on. Training generators change the material used for later learning. RSI concerns revisions to the procedures that generate future improvements. The survey connects these mechanisms with healthcare evidence while recording mechanism change, performance benefit and clinical validation separately.

[![28 selected studies by update target and public month](assets/figures/timeline.svg?v=20261112-28)](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/#section-1)

## Start here

Six studies illustrated in the survey. The rows identify concrete update objects and evaluation designs, rather than rank methods.

| Study | Retained change and fixed components | Evaluation | Source and record |
| --- | --- | --- | --- |
| **MedExpMem** | Self-written pairwise differential-diagnosis notes change; VLM, retriever and prompts fixed. | Temporal split of 227 Eurorad 2025 cases; seven VLMs; RAG comparison and ablations. | [Paper](https://arxiv.org/html/2605.22872v1) · [Evidence](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/#feng2026medexpmem) |
| **MACRO** | Memory, composite tools and policy change; discovery/training design fixed. | Public imaging benchmarks and static/component comparisons. | [Paper](https://arxiv.org/abs/2603.05860) · [Evidence](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/#fan2026macro) |
| **TissueLab** | Tool classifiers and model preferences change; foundations/framework fixed. | Retrospective imaging/omics tasks and patient-level splits. | [Paper](https://arxiv.org/abs/2509.20279) · [Evidence](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/#coevolving2025) |
| **DiagAgent / DiagGym** | Diagnostic policy parameters change; DiagGym and reward procedure fixed. | Physician-validated diagnostic benchmark cases. | [Paper](https://arxiv.org/abs/2510.24654v2) · [Evidence](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/#qiu2025diaggym) |
| **ECG-RSI** | Waveform operators, prompts, skills and learner change; acceptance criteria fixed. | Patient-separated tests; frozen-generator-component controls; physician sample review. | [Paper](https://arxiv.org/html/2610.17718v1) · [Evidence](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/#wang2026ecgrsi) |
| **ReVision3D** | Perception adapters, training recipe and inference program change; LLM designer, verifier and objective fixed. | Test CT patients, partly reused from earlier comparisons; frontier, recipe-control and designer comparisons. | [Paper](https://arxiv.org/abs/2609.32984v2) · [Evidence](https://dengzhe-hou.github.io/RSI-Healthcare-Agents/map/#lee2026revision3d) |

## Recently added

We maintain this paper collection as new healthcare-agent studies appear. Studies first made available after the survey cutoff of 4 November 2026 will be listed here after review, with the newest additions first.

| Added | Study | Primary report | Update mechanism |
|---|---|---|---|
| - | No additions after the survey cutoff yet. | - | - |

[Suggest a paper, correction or scope question](https://github.com/dengzhe-hou/RSI-Healthcare-Agents/issues/new/choose). The 85-study survey snapshot remains fixed at [version 0.3.2](https://github.com/dengzhe-hou/RSI-Healthcare-Agents/tree/evidence-2026-11-04-v0.3.2/resources).

## Paper collection

Browse the full collection by evidence-map category.

- [Memory and experience](PAPERS.md#memory) (39 studies)
- [Skills and workflows](PAPERS.md#skills) (24 studies)
- [Parameters and generators](PAPERS.md#generators) (14 studies)
- [Contextual comparators](PAPERS.md#comparators) (8 studies)

## Data and templates

| Resource | Reuse it for |
| --- | --- |
| [85-study design matrix](resources/snapshots/2026-11-04/study_design_matrix.html) | Compare mutable objects, fixed components, controls and independent tests |
| [Evidence CSV](resources/snapshots/2026-11-04/evidence_map.csv) · [JSON](resources/snapshots/2026-11-04/evidence_map.json) | Reuse extraction records and original source locators |
| [Evaluation guide](resources/EVALUATION_DESIGN_TEMPLATE.pdf) · [templates](resources/templates/README.md) · [worked examples](resources/examples/worked_designs.json) | Plan and record an experiment |
| [Codebook](resources/CODEBOOK.md) · [coding guide](resources/EVIDENCE_CODING_GUIDE.md) | Interpret a field or apply the existing coding rules |
| [Search method](resources/snapshots/2026-11-04/SEARCH_METHOD.md) · [screening ledger](resources/snapshots/2026-11-04/screening_decisions.html) | Follow the search and 10,720 deduplicated screening decisions |
| [Source bibliography](resources/references_mapped.bib) · [complete S3 table](resources/snapshots/2026-11-04/mechanism_summaries.pdf) | Read all 85 source citations and extraction summaries |

The fixed release is [evidence-2026-11-04-v0.3.2](https://github.com/dengzhe-hou/RSI-Healthcare-Agents/tree/evidence-2026-11-04-v0.3.2). Website navigation is maintained separately from the evidence release.

## Rebuild the website

The site is static HTML, CSS and JavaScript. The data builder uses Python’s standard library, joins the released records by bibliography key, and uses the saved section/co-discussion index. It regenerates the network data and paper collection without changing the evidence snapshot.

```bash
python scripts/build_map.py
python scripts/build_references.py
python -m http.server 8000
```

Open `http://localhost:8000/`. See [map documentation](map/README.md) for the layout, survey-link provenance and optional LaTeX context refresh.

The bibliography rebuild uses `references/references.bib` in manuscript order. Authors can refresh it from the manuscript sources with `python scripts/build_references.py --bib /path/to/references.bib --bbl /path/to/main.bbl`. This exports only the entries cited in the BBL and preserves their numbering. Bibliography metadata follow the manuscript source and are not a new citation audit.

## Contribute

Use the [paper suggestion form](https://github.com/dengzhe-hou/RSI-Healthcare-Agents/issues/new?template=01-paper.yml), [correction form](https://github.com/dengzhe-hou/RSI-Healthcare-Agents/issues/new?template=02-correction.yml) or [scope question form](https://github.com/dengzhe-hou/RSI-Healthcare-Agents/issues/new?template=03-scope.yml). Paper suggestions ask for the report link and a short description of what the agent learns or updates. Code links are optional.

The authors review eligibility and evidence coding before adding studies. See [CONTRIBUTING.md](CONTRIBUTING.md) for details. Presentation changes and pull requests are also welcome.

## Citation

Use [CITATION.bib](CITATION.bib) or [CITATION.cff](CITATION.cff) to cite Preprints.org v2. The survey is also available on [alphaXiv (10.83249/f1ty-6988)](https://doi.org/10.83249/f1ty-6988). Cite the fixed evidence version when reusing its records, and credit the primary studies for their findings.

## Manuscript and review status

The revised survey is available on [Preprints.org (v2)](https://www.preprints.org/manuscript/202605.1547/v2) and [alphaXiv](https://www.alphaxiv.org/abs/2611.recursive-self-improvement-healthcare-agents), and has been submitted to Meta-Radiology. The [first Preprints.org version](https://www.preprints.org/manuscript/202605.1547/v1) was posted on 22 May 2026 under an earlier title. The repository provides the accompanying evidence and evaluation resources.

Screening and extraction were LLM-assisted. See [review status](resources/REVIEW_STATUS.md), [rights](resources/RIGHTS.md) and [versions](resources/VERSIONS.md). No additional open-content license has been selected. The bundled Newsreader, Inter and JetBrains Mono fonts retain their separate [SIL Open Font Licenses](assets/fonts/README.md).

## Website acknowledgments

The website layout and interactive presentation were inspired by [Continuous Language Models](https://continuous-lm.github.io/). This site uses an independent HTML, CSS and JavaScript implementation with its own interface palette and healthcare evidence data.
