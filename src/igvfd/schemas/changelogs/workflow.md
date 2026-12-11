## Changelog for *`workflow.json`*

### Minor changes since schema version 10

* Extend `collections` enum list to include `CATlas`.

### Schema version 10

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 9

* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.
* Update `source_url` regex to add `bitbucket\\.org/\\S+` as a pattern.
* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `preferred_assay_titles` enum list to include `4sU-SHARE-seq`.
* Extend `preferred_assay_titles` enum list to include `in vivo scMPRA`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.
* Extend `preferred_assay_titles` enum list to include `Parse TAP-seq`.
* Add calculated property `preferred_assay_slims`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.

### Schema version 9

* Adjust `preferred_assay_titles` enum list to remove `scATAC-seq`.

### Schema version 8

* Adjust `preferred_assay_titles` enum list to replace `perturb-SHARE-seq` with `MORF-SHARE-seq`.

### Minor changes since schema version 7

* Extend `preferred_assay_titles` enum list to include `MORF screen`.
* Extend `preferred_assay_titles` enum list to include `perturb-SHARE-seq`.
* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Update `workflow_version` regex to `^v(?!0\\.0\\.0$)([0-9]+[a-zA-Z0-9]*(\\.[0-9]+[a-zA-Z0-9]*){0,3})$`.
* Extend `preferred_assay_titles` enum list to include `CRISPR tiling screen reporter readout`.
* Extend `preferred_assay_titles` enum list to include `in vivo MPRA`.
* Extend `preferred_assay_titles` enum list to include `in vivo Perturb-seq`.
* Update `source_url` regex to include `https://developer.illumina.com`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.
* Update `source_url` regex to add `www\\.10xgenomics\\.com/\\S*` as a pattern.
* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.

### Schema version 7

* Extend `preferred_assay_titles` enum list to include `DUAL-IPA`.
* Extend `preferred_assay_titles` enum list to include `10x snATAC-seq with Scale pre-indexing`.
* Extend `preferred_assay_titles` enum list to include `snRNA-seq with Scale pre-indexing`.
* Adjust `preferred_assay_titles` enum list to remove `10x Scale pre-indexing`.

### Minor changes since schema version 6

* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `preferred_assay_titles` enum list to include `DNase-seq`.
* Add `preferred_assay_titles`.
* Update `source_url` regex to include `https://support.parsebiosciences.com/`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.

### Schema version 6

* Change `workflow_version` from an integer to a string.

### Minor changes since schema version 5

* Add `analysis_step_versions`.
* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Extend `status` enum list to include `preview`.
* Add `uniform_pipeline`.
* Extend `collections` enum list to include `VarChAMP`.

### Schema version 5

* Remove `publication_identifiers`.

### Minor changes since schema version 4

* Restrict `publication_identifiers` to submission by admins only.
* Add `publications`.
* Add `workflow_version`.
* Extend `collections` enum list to include `Vista`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.2`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.3`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.4`.

### Schema version 4

* Require `release_timestamp` for any objects with `released`, `archived`, or `revoked` status.

### Minor changes since schema version 3

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `release_timestamp`.
* Add `MPRAbase` to `collections`.

### Schema version 3

* Disallow empty strings in `description`.

### Schema version 2

* Rename `references` to `publication_identifiers`.
