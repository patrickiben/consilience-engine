# consilience-engine

[![reproduce](https://github.com/patrickiben/consilience-engine/actions/workflows/repro.yml/badge.svg)](https://github.com/patrickiben/consilience-engine/actions/workflows/repro.yml)
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/patrickiben/consilience-engine/main)

**What makes a group of genes stand out from its neighbors?** Expression patterns distinguish groups associated with cell types such as microglia. Protein structure highlights molecular families such as connexins. The study compares four kinds of evidence across **49 nervous-system groups and 18 immune-system groups**.

Try the six-item example. Change only the comparisons outside a group and see why the tighter group can be harder to recognize.

**[YouTube tutorial](https://youtu.be/RjR7vs8NzeQ)** · **[Educational companion (PDF)](https://github.com/patrickiben/consilience-engine/blob/main/education/COMPANION.pdf)** · [Interactive demo](https://patrickiben.github.io/patrickiben/studies/lenses/) · [Chapters and transcript](https://patrickiben.github.io/patrickiben/studies/lenses/transcript.html)

<a href="https://youtu.be/RjR7vs8NzeQ"><img src="https://raw.githubusercontent.com/patrickiben/patrickiben/main/docs/studies/lenses/cover.png" width="448" alt="Watch What Holds a Gene Set Together? Four Views of 410 Genes"></a>

The software compares human genes by protein structure, cell-type expression, interactions and biological processes. It builds a separate similarity graph for each source and measures how clearly each group stands out in each graph. The sources are InterPro, the Human Protein Atlas, STRING and Gene Ontology. You can explore the included examples offline.

## Corresponding manuscript

**Which data modality recognizes a gene set? A domain-agnostic consilience engine.**
Patrick Iben. [Author manuscript draft (PDF)](manuscript/consilience_PeerJ_draft.pdf),
13 July 2026; under review at *PeerJ*.
[Version and copyright](manuscript/README.md) ·
[Manuscript → code → demo map](https://github.com/patrickiben/patrickiben/blob/main/RESEARCH_MAP.md).
The [Zenodo DOI](https://doi.org/10.5281/zenodo.21399794) identifies the **software archive**;
the manuscript PDF has no assigned preprint DOI. The PDF retains the author's copyright and is
excluded from the code's MIT license.

[Concise study guide and complete reading companion](education/README.md): source-linked
explanations, worked examples, and answered exercises for this manuscript draft.

## The principle it operationalises

Across the nervous and immune systems, biological entity-classes have **distinct specialized diagnostic lenses**:

| entity class | revealed by | example |
|---|---|---|
| **cell type** | expression | microglia, T-cell, BBB endothelium |
| **molecular family** | structure | iGluR, TLRs, MHC, connexins |
| **functional / disease module** | interaction | inflammasome, synaptic-vesicle release |

Structure and expression scores showed a **weak negative correlation** (r = −0.29 for the nervous system and −0.27 for the immune system). It explained less than 10% of the variation in each case. Interaction scores recognized a wide range of groups. Comparing the four graphs shows what each misses.

## Install

```bash
pip install -e .          # from this directory
```

Requires Python ≥3.12; deps: numpy, scipy, scikit-learn, networkx. All data sources are keyless/public.

## Use (library)

```python
from consilience import lenses, engine
components = {"T-cell": ["CD3D","CD3E","CD8A","LCK","ZAP70"],
             "TLR-family": ["TLR1","TLR2","TLR3","TLR4","TLR7","TLR9"]}
genes = sorted({g for v in components.values() for g in v})
ids  = lenses.resolve_ids(genes)
sims = {"interaction": lenses.interaction_sim(genes),
        "structure":   lenses.structure_sim(genes),
        "process":     lenses.process_sim(genes)}
sims["expression"], _ = lenses.expression_sim(genes, ids, hpa_field="RNA blood cell specific nTPM")
report = engine.run(components, sims)
print("structure-expression r =", engine.structure_expression_orthogonality(report))
```

## Use (CLI): config-driven, path-independent, cached

A domain is one self-contained JSON config (components + the right expression field for the tissue):

```json
{ "name": "cardiac",
  "expression_field": "RNA single cell type specific nCPM",
  "components": { "Cardiomyocyte": ["TNNT2","MYL7", ...], "CardiacIonChannel": ["SCN5A", ...], ... } }
```

```bash
python -m consilience run examples/cardiac.json          # third domain, no code edits
python -m consilience run examples/immune.json
scripts/repro.sh                                          # one command, both example domains
```

The supplied examples reproduce **offline** from snapshots in `examples/.consilience_cache/`.
Each snapshot records its gene set, tissue field, human species and provider/implementation contract.
Custom runs use fingerprinted caches in `.consilience_cache/` beside the config, so changing genes or
the expression field cannot silently reuse another analysis. `--refresh` fetches current data for that
run without overwriting deposited example snapshots; default example runs keep using the archive.
Live providers can change, and the original snapshots' exact provider release dates were not recorded.
Unlabelled caches from earlier versions are refetched. The implemented providers currently support
human genes only (`species: 9606`). Pick the HPA expression field for your tissue:
`RNA single nuclei brain specific nCPM` (brain) · `RNA blood cell specific nTPM` (immune) ·
`RNA single cell type specific nCPM` (pan-tissue: heart, kidney, etc.).

Offline self-test: `python tests/test_engine.py`.

## Reproduce in a container (Docker / Code Ocean)

The example-domain reports and class-recovery multiverse reproduce offline from shipped caches and
inputs, with no network at run time:

```bash
docker build -t consilience .
docker run --rm consilience        # runs ./run
```

`run` is the one-command reproduction and the Code Ocean capsule entrypoint (see
[CODE_OCEAN.md](CODE_OCEAN.md)): absolute-path guard, unit + property + metamorphic tests, teeth
check, symbolic re-derivation, offline domain reproduction, the numeric gate, and a
**method-invariance multiverse** (`robustness/method_invariance.py`) that re-checks the unsupervised
class-recovery across four clustering algorithms and fails if the recovery stops holding. The same
steps run in the CI matrix on Python 3.12 and 3.13.

## What you get back

For every component: per-lens **separation** (within- vs between-component similarity), a **permutation-null
z and p**, the **best lens**, and an entity-class **label** (cell-type / molecular-family / functional-module).
Plus the cross-lens **consilience matrix** and the weak **structure–expression** anti-correlation (r ≈ −0.29, not orthogonality).

## Status

v1.0.0 (engine + four lenses + config-driven CLI). Included: an offline caching layer, unit + property +
metamorphic tests under continuous integration, and a deposited literature-based-discovery benchmark. Built
from a 410-gene/49-component nervous-system map and a 132-gene/18-component immune replication (see
[`robustness/data/lens_map.json`](robustness/data/lens_map.json) and
[`robustness/data/immune_lens_map.json`](robustness/data/immune_lens_map.json)). Possible future work:
more lenses (genetics, pathways, proteomics).

The [Zenodo software archive](https://doi.org/10.5281/zenodo.21399794) and
[OSF code/data deposit](https://doi.org/10.17605/OSF.IO/ZKTRJ) provide the citable release and companion
derived data. The full manuscript figure inputs and literature-discovery benchmark are external deposit
artifacts; they are not generated by `run`. See [figures/README.md](figures/README.md) for the manifest
and optional installation command.

## Caveats (honest)

- STRING aggregates text-mining, so it is a near-universal detector but partly reflects co-citation.
- Component definitions are user-supplied; the engine uses them only as labels, never to build similarities.
- The expression lens is tissue-specific (a brain field is blind to peripheral systems; pick the right one).
- Separation z rises with group size, so compare raw separation across components, not z alone.
