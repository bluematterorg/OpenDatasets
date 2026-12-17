# Catalog identity cleanup — 2026-12-17

An independent metadata audit of 1,075 catalog records identified two redundant
registrations. This cleanup retains the established canonical IDs, consolidates
useful source evidence, and removes the redundant JSON records. Historical
detail-page slugs continue to resolve through the frontend catalog service.

| Retired ID | Canonical ID | Evidence |
| --- | --- | --- |
| `weatherbench2` | `weatherbench-2` | Same benchmark preprint (arXiv:2308.15560), journal DOI 10.1029/2023MS004019, and [official repository](https://github.com/google-research/weatherbench2) |
| `uci-online-shoppers-intention` | `online-shoppers-purchasing-intention` | Same [UCI record 468](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset), dataset DOI 10.24432/C5F88Q, paper DOI 10.1007/s00521-018-3523-0 and 12,330 sessions |

The catalog now has 1,073 metadata records. This is a record-identity cleanup,
not a claim that the raw samples in distinct benchmarks never overlap.

## Related source-backed corrections

- WeatherBench 2: [official data guide](https://weatherbench2.readthedocs.io/en/latest/data-guide.html)
  describes multiple archives and distinct usage terms. Removed unsupported
  aggregate sizes and splits; commercial use is unknown until a chosen data
  product's license is checked.
- BraTS: the [series index](https://www.med.upenn.edu/cbica/brats/) lists separate
  annual editions. The general `brats` record describes the series, not a
  single cohort. The 2,040 subjects (1,251 train, 219 validation, 570 test)
  belong to the [2021 edition, Table 1](https://arxiv.org/abs/2107.02314).
  Do not sum annual cohorts as independent subjects. The historical
  [2017 TCGA annotation paper](https://doi.org/10.1038/sdata.2017.117) remains
  a source reference for the series.
- [Twitch Social Networks](https://snap.stanford.edu/data/twitch-social-networks.html):
  six graphs with 34,118 summed node entries; no claim that these are
  34,118 unique users across graphs. The separate [Twitch Gamers](https://snap.stanford.edu/data/twitch_gamers.html)
  network has 168,114 nodes, and its paper is arXiv:2101.03091.
- Duplicate screening now includes separator-normalized identifiers with
  independent source corroboration and numeric UCI homepage IDs, preserving
  legitimate benchmark families and separate releases. Regression tests cover
  both missed duplicates and non-duplicate cases. The PR scientific review blocks
  high-confidence identity matches from these two rules.

Historical milestone snapshots and evidence manifests are deliberately unchanged.
