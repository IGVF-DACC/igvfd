## Changelog for *`curated_set.json`*

### Minor changes since schema version 12

* Extend `collections` enum list to include `CATlas`.

### Schema version 12

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 11

* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.
* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `preferred_assay_titles` enum list to include `4sU-SHARE-seq`.
* Update `dbxrefs` regex to add `ENCODE` as a namespace.
* Extend `preferred_assay_titles` enum list to include `in vivo scMPRA`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.
* Extend `preferred_assay_titles` enum list to include `Parse TAP-seq`.
* Extend `file_set_type` enum list to include `pathway gene mapping`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.

### Schema version 11

* Adjust `preferred_assay_titles` enum list to remove `scATAC-seq`.

### Minor changes since schema version 10

* Add calculated property `versions`.

### Schema version 10

* Adjust `preferred_assay_titles` enum list to replace `perturb-SHARE-seq` with `MORF-SHARE-seq`.

### Minor changes since schema version 9

* Extend `preferred_assay_titles` enum list to include `MORF screen`.
* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Extend `preferred_assay_titles` enum list to include `CRISPR tiling screen reporter readout`.
* Add calculated property `preferred_assay_slims`.
* Extend `preferred_assay_titles` enum list to include `in vivo MPRA`.
* Extend `preferred_assay_titles` enum list to include `in vivo Perturb-seq`.
* Add `assay_term`.
* Add `preferred_assay_titles`.
* Add calculated property `assay_titles`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.
* Update `aliases` regex to add `yang-li` as a namespace.
* Add `is_on_anvil`.
* Extend `file_set_type` enum list to include `external sequencing data`.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.

### Schema version 9

* Rename `file_set_type` enum `primer design` to `enrichment designs`.

### Minor changes since schema version 8

* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.
* Update `dbxrefs` regex to allow MaveDB score set URNs.
* Add calculated property `superseded_by`.
* Add `supersedes`.
* Extend `file_set_type` enum list to include `functional effect`.
* Extend `file_set_type` enum list to include `QTL`.
* Extend `file_set_type` enum list to include `pipeline parameters`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.
* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `file_set_type` enum list to include `primer design`.
* Add calculated property `data_use_limitation_summaries`.
* Add calculated property `controlled_access`.
* Add calculated property `construct_library_sets`.
* Extend `file_set_type` enum list to include `training data for predictive models`.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Extend `status` enum list to include `preview`.
* Rename calculated property `input_file_set_for` to `input_for`.
* Extend `collections` enum list to include `VarChAMP`.
* Add `control_type`.

### Schema version 8

* Remove `publication_identifiers`.

### Minor changes since schema version 7

* Restrict `publication_identifiers` to submission by admins only.
* Add `publications`.
* Extend `file_set_type` enum list to include `editing templates`.
* Extend `collections` enum list to include `Vista`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.2`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.3`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.4`.
* Add calculated property `input_file_set_for`.

### Schema version 7

* Require `release_timestamp` for any objects with `released`, `archived`, or `revoked` status.

### Minor changes since schema version 6

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `release_timestamp`.
* Add `MPRAbase` to `collections`.
* Add `barcodes` to `file_set_type`.

### Schema version 6

* Disallow empty strings in `description`.

### Minor changes since schema version 5

* Rename `assembly` to `assemblies`.
* Rename `transcriptome_annotation` to `transcriptome_annotations`.
* Expand `file_set_type` enum list to include `external data for catalog`.

### Schema version 5

* Rename `curated_set_type` to `file_set_type`.
* Make `samples` and `donors` mutually exclusive.

### Minor changes since schema version 4

* Expand `collections` enum list to include `ClinGen`, `GREGoR`, `IGVF_catalog_beta_v0.1`, and `MaveDB`.

### Schema version 4

* Rename `references` to `publication_identifiers`.

### Minor changes since schema version 3

* Add `files`.
* Add `dbxrefs`.
* Add `guide RNAs` to `curated_set_type`.
* Add `control_for`.

### Schema version 3

* Change `accessionType` to `DS`

### Schema version 2

* Rename `sample` to `samples`.
* Rename `donor` to `donors`.
