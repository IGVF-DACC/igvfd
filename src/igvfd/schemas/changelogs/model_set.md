## Changelog for *`model_set.json`*

### Minor changes since schema version 11

* Extend `collections` enum list to include `CATlas`.
* Extend `file_set_type` enum list to include `Markov model`.
* Extend `file_set_type` enum list to include `linear regression`.

### Schema version 11

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 10

* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.
* Update `model_zoo_location` regex to add `huggingface\\.co/\\S*` as a pattern.
* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `preferred_assay_titles` enum list to include `4sU-SHARE-seq`.
* Extend `preferred_assay_titles` enum list to include `in vivo scMPRA`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.
* Extend `preferred_assay_titles` enum list to include `Parse TAP-seq`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.

### Schema version 10

* Adjust `preferred_assay_titles` enum list to remove `scATAC-seq`.

### Schema version 9

* Adjust `preferred_assay_titles` enum list to replace `perturb-SHARE-seq` with `MORF-SHARE-seq`.

### Minor changes since schema version 8

* Extend `preferred_assay_titles` enum list to include `MORF screen`.
* Extend `preferred_assay_titles` enum list to include `perturb-SHARE-seq`.
* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Extend `preferred_assay_titles` enum list to include `CRISPR tiling screen reporter readout`.

### Schema version 8

* Adjust `preferred_assay_titles` enum list to remove `MULTI-seq`.
* Adjust `preferred_assay_titles` enum list to remove `smFISH`.
* Adjust `preferred_assay_titles` enum list to remove `MERFISH`.
* Adjust `preferred_assay_titles` enum list to remove `HCR-FlowFISH screen`.
* Adjust `preferred_assay_titles` enum list to remove `MIAA`.
* Adjust `preferred_assay_titles` enum list to remove `snmC-Seq2`.
* Adjust `preferred_assay_titles` enum list to remove `HT-recruit`.

### Schema version 7

* Add `assay_terms`.
* Add calculated property `assay_titles`.

### Minor changes since schema version 6

* Add calculated property `preferred_assay_slims`.
* Extend `preferred_assay_titles` enum list to include `in vivo MPRA`.
* Extend `preferred_assay_titles` enum list to include `in vivo Perturb-seq`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.
* Update `aliases` regex to add `yang-li` as a namespace.
* Add `is_on_anvil`.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.
* Add `doi`.
* Extend `preferred_assay_titles` enum list to include `MAVE`.
* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.
* Update `dbxrefs` regex to allow MaveDB score set URNs.
* Extend `preferred_assay_titles` enum list to include `Multiome Perturb-seq`.
* Add calculated property `superseded_by`.
* Add `supersedes`.

### Schema version 6

* Extend `preferred_assay_titles` enum list to include `DUAL-IPA`.
* Extend `preferred_assay_titles` enum list to include `10x snATAC-seq with Scale pre-indexing`.
* Extend `preferred_assay_titles` enum list to include `snRNA-seq with Scale pre-indexing`.
* Adjust `preferred_assay_titles` enum list to remove `10x Scale pre-indexing`.

### Minor changes since schema version 5

* Extend `preferred_assay_titles` enum list to include `DNase-seq`.
* Add `preferred_assay_titles`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.
* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `file_set_type` enum list to include `logistic regression`.
* Add calculated property `data_use_limitation_summaries`.
* Add calculated property `controlled_access`.
* Add calculated property `construct_library_sets`.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.

### Schema version 5

* Add calculated property `software_versions`.
* Remove `software_version`.

### Minor changes since schema version 4

* Allow submission of `donors`.
* Allow submission of `samples`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Rename calculated property `input_file_set_for` to `input_for`.
* Add calculated property `externally_hosted`.
* Add `external_input_data`.
* Extend `collections` enum list to include `VarChAMP`.
* Update calculation of `summary`.
* Add `control_type`.

### Schema version 4

* Remove `publication_identifiers`.

### Minor changes since schema version 3

* Add `assessed_genes`.
* Restrict `publication_identifiers` to submission by admins only.
* Add `publications`.
* Extend `file_set_type` enum list to include `variant binding effect`.
* Extend `collections` enum list to include `Vista`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.2`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.3`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.4`.
* Add calculated property `input_file_set_for`.

### Schema version 3

* Require `release_timestamp` for any objects with `released`, `archived`, or `revoked` status.

### Minor changes since schema version 2

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `release_timestamp`.
* Add `MPRAbase` to `collections`.
* Add calculated `submitted_files_timestamp`.

### Schema version 2

* Disallow empty strings in `description`.

### Minor changes since schema version 1
* Expand `collections` enum list to include `ClinGen`, `GREGoR`, `IGVF_catalog_beta_v0.1`, and `MaveDB`.
