# Disentangle Lab

[![arXiv:2607.00185](https://img.shields.io/badge/arXiv-2607.00185%20(Khipu)-b31b1b.svg)](https://arxiv.org/abs/2607.00185)
[![arXiv:2606.23943](https://img.shields.io/badge/arXiv-2606.23943%20(QuechuaTok)-b31b1b.svg)](https://arxiv.org/abs/2606.23943)
[![Interactive Explorer](https://img.shields.io/badge/Khipu%20Explorer-Live%20GitHub%20Pages-0F766E.svg)](https://disentangle-lab.github.io/khipu-structural-graphs/)
[![Zenodo: 11 Software DOIs](https://img.shields.io/badge/Zenodo-11%20Archived%20DOIs-1D4ED8.svg)](#the-andean-khipu-research-program)
[![Data: OKR v2.1.0](https://img.shields.io/badge/Data-OKR%20v2.1.0-2563EB.svg)](https://doi.org/10.5281/zenodo.18025748)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-475569.svg)](https://github.com/Disentangle-Lab)

**Computational research in structural graphs, statistical grammar, low-resource languages, and ancient recording systems.**  
*Founded and led by **Maria Contreras**.*

---

## The Andean Khipu Research Program

Our flagship research program investigates Inka and colonial-era knotted-cord records (**khipus**) at full corpus scale across the [Open Khipu Repository (OKR v2.1.0)](https://doi.org/10.5281/zenodo.18025748), the [Khipu Field Guide (KFG)](https://github.com/khipufieldguide/data-science-khipu-article), and colonial transcription corpora (*Textos Andinos* & Santa Valley 1670).

Rather than relying on uncalibrated corpus aggregations, the five repositories below form a progressive, self-auditing pipeline — moving from machine learning and confound audits to cross-repository concordance, within-khipu statistical grammar, typed graph modeling, and pre-registered colonial schema alignment:

| Stage | Repository | Core Focus | Key Highlight / Artifact |
|---|---|---|---|
| **1. Corpus ML & Confound Audit** | [**Khipu-ML**](https://github.com/Disentangle-Lab/Khipu-ML) | Corpus-wide clustering, provenance classification & moiety replication (`619` khipus, `27` features) | Late Horizon imperial style (`F1 = 0.86`), Santa Valley moiety replication & museum/cataloger confound audit · [arXiv:2607.00185](https://arxiv.org/abs/2607.00185) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24619584) |
| **2. Cross-Repository Concordance** | [**khipu-okr-kfg-concordance**](https://github.com/Disentangle-Lab/khipu-okr-kfg-concordance) | 1-to-1 physical matching & cord-level schema audit between OKR v2.1.0 and KFG (`n = 611`) | `100%` twist/attachment agreement (`33,752` aligned pendants), `93.7%` clean decimal concordance & detection of `2,313` silently dropped subsidiaries in KFG summaries · [Zenodo DOI](https://doi.org/10.5281/zenodo.24619587) |
| **3. Within-Khipu Grammar** | [**khipu-intra-grammar**](https://github.com/Disentangle-Lab/khipu-intra-grammar) | Paired within-specimen permutation & circular-shift nulls (`n = 512` khipus, BH-FDR `q < 0.05`) | Tabular positional homology in color (`44.5%`, `p = 4.9×10⁻³³`) and numeric values (`40.8%`, `p = 2.9×10⁻³⁵`) + null-calibrated sum detection · [Zenodo DOI](https://doi.org/10.5281/zenodo.24619730) |
| **4. Structural Graphs & Explorer** | [**khipu-structural-graphs**](https://github.com/Disentangle-Lab/khipu-structural-graphs) | Typed `NetworkX` graphs, chromatic grammars, exact top-cord sums, preservation controls & within-khipu FE models | `35.2%` exact top-cord cluster sums (`>5×` null, `p = 0.001`), forensic audit of `28` physical vs. `13` DB-artifact inter-khipu links, `7` figures, CI & [**Live Explorer**](https://disentangle-lab.github.io/khipu-structural-graphs/) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24619732) |
| **5. Pre-Registered Alignment** | [**khipu-semantic-alignment**](https://github.com/Disentangle-Lab/khipu-semantic-alignment) | SHA-256 pre-registered archive invariance, 3D tabular taxonomy (color, magnitude & subsidiaries) & colonial alignment | Locked `PREREGISTRATION.md` (`SHA-256`), archive-size controlled invariance, outlier audit & transparent null reporting on *Textos Andinos* / Santa Valley 1670 · [Zenodo DOI](https://doi.org/10.5281/zenodo.24610674) |

---

## Low-Resource, Ancient & Andean Languages

From input tokenization and multimodal script fusion to historical diplomatic digitization, CLDF standardization, and inference-time KV-cache compression, we build open resources and evaluate where standard NLP and LLM pipelines break on agglutinative, extinct, low-resource, and historical languages such as Southern Quechua, Puquina, Mochica (Muchik), Cholón (Seeptsá), Sechura (Sec), and Earlier Egyptian:

| Repository | Language / Focus | Key Highlight / Artifact |
|---|---|---|
| [**sechura-nlp-legacy**](https://github.com/Disentangle-Lab/sechura-nlp-legacy) | Sechura / Sec (`sech1236`) & parallel Tallán comparative lexicon (Colán `cola1238`, Catacaos `cata1293`) — `cholon-nlp-legacy` schema parity, CLDF 1.0 Wordlist, versioned orthography & zero-shot bootstrap evaluation probe | `167` verified lexical units (`81` Sechura: `43` Martínez Compañón c. 1790 + `38` Richard Spruce 1863 via Urban 2015 [CC BY 4.0], `23` with critical corrections/alternatives; `86` Tallán comparative); dual license (**Apache-2.0** code / **CC BY 4.0** data); zero-shot OpenAI BPE probe (`n_boot=2000`, 95% diff CI: `+0.52 [+0.27, +0.78]` tok/word vs. Spanish MC 1790 anchor) · [Hugging Face (v0.3.0)](https://huggingface.co/datasets/makitty/sechura-nlp-legacy) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24949559) |
| [**cholon-nlp-legacy**](https://github.com/Disentangle-Lab/cholon-nlp-legacy) | Cholón / Seeptsá (`cht` / `chol1284`) traceable 12-column database (`cholon_raw` + `cholon_norm` + `gloss_status`), versioned `v1.0.0` orthography rules, 100% visually verified colonial & 20th-c. transcriptions, gold morphological segmentation & non-circular OOD tokenization benchmark | `733` verified units across `259` unique stems (`658` Mata 1748 [1772] Books I–III & V incl. active/causative verbs, `43` Martínez Compañón c. 1790, `32` Tessmann 1930 with 12 OCR fixes), `638` gold words (`175` stems); on non-circular **OOD** (`MC1790 + Tessmann`, `n=68`), rule-based `CholonRuleSeg` (`0.4638` MBA-F1, `55.9%` exact, `1.23×` fert.) nearly doubles `Unigram-512` (`0.2367`) & `BPE-512` (`0.2312`) · [Hugging Face (v0.3.0)](https://huggingface.co/datasets/makitty/cholon-nlp-legacy) |
| [**mochica-nlp-legacy**](https://github.com/Disentangle-Lab/mochica-nlp-legacy) | Mochica / Muchik (`omc` / `moch1259`) multi-source orthography normalizer, `pycldf`-validated CLDF + SQLite lexicon, 1607 Oré, 1644 Carrera & 1921 Villarreal Eten diplomatic corpora, Leipzig IGT, morphological (`PRPE` vs. `Morfessor`) & LingPy diachronic benchmarks | `359` Carrera 1644 blocks (`4,640` tokens) + `83` Oré 1607 Mochica blocks (`2,033` tokens) + `75` Villarreal 1921 Eten entries (`48` explicit `1644→1921` cognates), `590` attestations → `521` lexemes, `210` IGT; **`PRPE-Mochica` beats `Morfessor 2.0`** (`61.77%` vs. `48.75%` `MorphAcc`, `0.5146` vs. `0.3792` F1); LingPy quantifies `e→æ`/`u→æ` (`1607→1644`) & `100%` `<ng>`/`<æ>` loss + `l→j` (`1644→1921`) · [Hugging Face](https://huggingface.co/datasets/makitty/mochica-nlp-legacy) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24770362) |
| [**puquina-nlp-legacy**](https://github.com/Disentangle-Lab/puquina-nlp-legacy) | Puquina (`puq`) 1607 diplomatic VLM digitization (Oré 1607, BNP), Leipzig IGT corpus, 334-root lexicon & persistent KV-Caching grammar engine | `318` lexicon-audited 300 DPI blocks (`57` Puquina pages), `90` Leipzig IGT records, `334` roots (Emlen et al. 2023), zero-leakage liturgical splits & `100%` KV-cache hit (`26.2K` tokens, `2.2×` speedup) · [Hugging Face](https://huggingface.co/datasets/makitty/puquina-nlp-legacy) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24769368) |
| [**QuechuaTok**](https://github.com/Disentangle-Lab/QuechuaTok) | Southern Quechua morphological tokenization benchmark (BPE, Unigram LM, WordPiece vs. rule-based **PRPE**) | `PRPE MorphAcc: 83.33%`, pip-installable zero-training segmenter (`pip install "git+https://github.com/Disentangle-Lab/QuechuaTok.git"`) · [arXiv:2606.23943](https://arxiv.org/abs/2606.23943) · [Zenodo DOI](https://doi.org/10.5281/zenodo.24619087) |
| [**HieroTok**](https://github.com/Disentangle-Lab/HieroTok) | Earlier Egyptian morphological & multimodal hieroglyphic tokenization benchmark (TLA v18-premium; `UPOS` & Earlier Egyptian → German MT, `10` seeds) | Intrinsic boundary F1 (`PRPE+roots: 0.894`) does not predict downstream POS/MT due to OOV stem coverage (`ρ = -0.75, p = 0.002`); determinative double dissociation (`-8.29 pp` OOV on final-sign drop); multimodal `translit + glyphs` wins `10/10` seeds (`+1.14 pp` / `+7.10 pp` OOV POS, `+1.77 chrF` / `+1.72 BLEU` MT, Holm-Wilcoxon `p ≤ 0.0098`), CI & pip-installable `hierotok` package · [Zenodo DOI](https://doi.org/10.5281/zenodo.24618798) |
| [**kv-cache-low-resources**](https://github.com/Disentangle-Lab/kv-cache-low-resources) | Cross-lingual calibration bias in low-rank KV-cache compression (`en`, `es`, `fi`, Ayacucho Quechua `qu`) on Qwen3-1.7B | Values (`V`) carry severe cross-lingual penalties (`+75.1%` PPL on Quechua FLORES-200) while Keys (`K`) are nearly language-agnostic once the position-0 attention sink is explicitly protected · [Zenodo DOI](https://doi.org/10.5281/zenodo.24619734) |

---

## Interactive Tooling

- **🧶 [Khipu Structural Graph Explorer](https://disentangle-lab.github.io/khipu-structural-graphs/):** Browser-based viewer for all **619 khipus** and **54,403 cords** in OKR v2.1.0 — featuring true Ascher ISCC-NBS textile RGB colors, Anatomical Khipu & Tree Graph views, exact top-cord summation badges, preservation overlays, cord-level knot inspection, and one-click navigation across the 13 confirmed physically linked khipu assemblies.

---

## Methodological & Open-Science Principles

- **Within-specimen paired controls:** Every specimen acts as its own control via within-khipu permutations, circular shifts, and fixed-effects models with khipu-clustered standard errors.
- **Forensic data hygiene:** Relational integrity, orphan foreign keys, physical cord breakage (`TERMINATION`), and cataloger coverage (`CREATED_BY`) are audited and reported explicitly before hypothesis testing.
- **Pre-registration & transparent nulls:** Null results (such as survivorship-bias reversals, fixed binary `R/V ↔ S/Z` non-universality, and pre-registered colonial alignment tests) are published with the same rigor as positive findings.
- **Full reproducibility:** Open code (**Apache-2.0** across the Khipu program; **CC BY-SA 4.0** / **CC BY 4.0** across linguistic corpora; see each repository's `LICENSE` and `NOTICE`), permanent **Zenodo DOIs** across core repositories, automated CI checks, and public primary datasets ([OKR v2.1.0](https://doi.org/10.5281/zenodo.18025748), KFG, *Textos Andinos*, [Puquina](https://huggingface.co/datasets/makitty/puquina-nlp-legacy), [Mochica](https://huggingface.co/datasets/makitty/mochica-nlp-legacy), [Cholón](https://huggingface.co/datasets/makitty/cholon-nlp-legacy), [Sechura](https://huggingface.co/datasets/makitty/sechura-nlp-legacy), and [TLA Earlier Egyptian v18-premium](https://huggingface.co/datasets/thesaurus-linguae-aegyptiae/tla-Earlier_Egyptian_original-v18-premium)).

---

*Maintained by [Maria Contreras](https://github.com/mcontrerasmalpar-pixel) ([ORCID: 0009-0003-0749-4971](https://orcid.org/0009-0003-0749-4971)) · **Disentangle Lab***