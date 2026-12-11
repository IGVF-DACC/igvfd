## Changelog for *`model_file.json`*

### Minor changes since schema version 4

* Extend `collections` enum list to include `CATlas`.

### Schema version 4

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 3

* Extend `catalog_collections` enum list to include `coding_variants_proteins_proteins`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genomic_elements`.
* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.

### Schema version 3

* Remove `catalog_adapters`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genes`.
* Extend `catalog_collections` enum list to include `genomic_elements_genomic_elements`.
* Extend `catalog_collections` enum list to include `gene_programs`.
* Extend `catalog_collections` enum list to include `genes_gene_programs`.
* Extend `catalog_collections` enum list to include `gene_programs_gene_programs`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_biosamples`.
* Extend `catalog_collections` enum list to include `mm_variants_biosamples`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_mm_genes`.

### Minor changes since schema version 2

* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.
* Extend `catalog_collections` enum list to include `genomic_elements_phenotypes`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.
* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Add calculated property `preferred_assay_slims`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.
* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.
* Add `checkfiles_timestamp`.
* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.
* Add calculated property `superseded_by`.
* Add `supersedes`.
* Add `catalog_class`.
* Add `catalog_notes`.
* Add `catalog_collections`.
* Extend `content_type` enum list to include `neural network architecture and edge weights`.
* Extend `file_format` enum list to include `zip`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Add calculated property `workflows`.
* Remove calculated property `workflow`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.
* Extend `content_type` enum list to include `covariance matrix`.

### Schema version 2

* Add calculated property `preferred_assay_titles`
* Adjust `derived_manually` to have default value `False`.

### Minor changes since schema version 1

* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `file_format` enum list to include `pkl`.
* Extend `content_type` enum list to include `feature weights`.
* Allow `controlled_access` files to be released without `anvil_url`.
* Add `catalog_adapters`.
* Extend `content_type` enum list to include `protein language model`.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.
* Add `workflow`.
* Extend `content_type` enum list to include `neural network architecture`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Add `checkfiles_version`.
* Extend `file_format` enum list to include `pt`.
* Extend `upload_status` enum list to include `validation exempted`.
* Extend `status` enum list to include `preview`.
* Update `dbxrefs` regex to add `Kipoi` as a namespace.
* Add `external_host_url`.
* Add `externally_hosted`.
* Add `derived_manually`.
* Extend `collections` enum list to include `VarChAMP`.
* Extend `content_type` enum list to include `SNP effect matrix`.
* Add calculated property `assay_titles`.
* Update calculation of `summary`.
* Add `analysis_step_version`.
* Add calculated property `input_file_for`.
