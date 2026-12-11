## Changelog for *`matrix_file.json`*

### Minor changes since schema version 12

* Extend `collections` enum list to include `CATlas`.
* Extend `content_type` enum list to include `motif compendium`.

### Schema version 12

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 11

* Extend `catalog_collections` enum list to include `coding_variants_proteins_proteins`.
* Extend `content_type` enum list to include `transcriptome distance matrix`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genomic_elements`.
* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genes`.
* Extend `catalog_collections` enum list to include `genomic_elements_genomic_elements`.
* Extend `catalog_collections` enum list to include `gene_programs`.
* Extend `catalog_collections` enum list to include `genes_gene_programs`.
* Extend `catalog_collections` enum list to include `gene_programs_gene_programs`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_biosamples`.
* Extend `catalog_collections` enum list to include `mm_variants_biosamples`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_mm_genes`.
* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `content_type` enum list to include `cell by multiplexing oligo matrix`.
* Extend `content_type` enum list to include `cell by peak and guide matrix`.
* Extend `content_type` enum list to include `cell by gene and peak and guide matrix`.
* Extend `content_type` enum list to include `sequence motifs`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.
* Extend `content_type` enum list to include `labeling splicing cell by gene matrix`.
* Extend `catalog_collections` enum list to include `genomic_elements_phenotypes`.
* Extend `content_type` enum list to include `cell by gene program matrix`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.

### Schema version 11

* Remove `principal_dimension`.
* Remove `secondary_dimensions`.

### Minor changes since schema version 10

* Extend `content_type` enum list to include `donor by gene matrix`.

### Schema version 10

* Remove calculated property `content_summary`.
* Extend `content_type` enum list to include `allele specific cell by gene matrix`.
* Extend `content_type` enum list to include `annotated cell by gene matrix`.
* Extend `content_type` enum list to include `annotated cell by gene and guide matrix`.
* Extend `content_type` enum list to include `annotated cell by guide matrix`.
* Extend `content_type` enum list to include `annotated cell by peak matrix`.
* Extend `content_type` enum list to include `cell by bin contact matrix`.
* Extend `content_type` enum list to include `cell by bin methylation count matrix`.
* Extend `content_type` enum list to include `cell by gene matrix`.
* Extend `content_type` enum list to include `cell by gene and guide matrix`.
* Extend `content_type` enum list to include `cell by gene and guide and multiplexing oligo matrix`.
* Extend `content_type` enum list to include `cell by gene and multiplexing oligo matrix`.
* Extend `content_type` enum list to include `cell by gene and peak matrix`.
* Extend `content_type` enum list to include `cell by guide matrix`.
* Extend `content_type` enum list to include `cell by peak matrix`.
* Extend `content_type` enum list to include `cell by position methylation count matrix`.
* Extend `content_type` enum list to include `cell by UMI count matrix`.
* Extend `content_type` enum list to include `kallisto cell by gene matrix`.
* Extend `content_type` enum list to include `mitochondrial variants by cell heteroplasmy matrix`.
* Extend `content_type` enum list to include `spot by gene matrix`.
* Adjust `content_type` enum list to remove `allele specific sparse gene count matrix`.
* Adjust `content_type` enum list to remove `annotated multimodal CRISPR matrix`.
* Adjust `content_type` enum list to remove `annotated sparse gene count matrix`.
* Adjust `content_type` enum list to remove `annotated sparse peak count matrix`.
* Adjust `content_type` enum list to remove `filtered feature barcode matrix`.
* Adjust `content_type` enum list to remove `kallisto single cell RNAseq output`.
* Adjust `content_type` enum list to remove `methylation count matrix`.
* Adjust `content_type` enum list to remove `mitochondrial DNA heteroplasmy`.
* Adjust `content_type` enum list to remove `raw feature barcode matrix`.
* Adjust `content_type` enum list to remove `sample barcode count matrix`.
* Adjust `content_type` enum list to remove `sparse gene count matrix`.
* Adjust `content_type` enum list to remove `sparse peak count matrix`.
* Adjust `content_type` enum list to remove `sparse transcript count matrix`.
* Adjust `content_type` enum list to remove `transcriptome annotations`.

### Minor changes since schema version 9

* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Add calculated property `preferred_assay_slims`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.
* Extend `secondary_dimensions` enum list to include `multiplexing oligo`.
* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `content_type` enum list to include `allele specific sparse gene count matrix`.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.
* Extend `content_type` enum list to include `methylation count matrix`.
* Add `checkfiles_timestamp`.
* Extend `content_type` enum list to include `annotated sparse gene count matrix`.
* Extend `content_type` enum list to include `annotated sparse peak count matrix`.
* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.
* Add calculated property `superseded_by`.
* Add `supersedes`.
* Add `catalog_class`.
* Add `catalog_notes`.
* Add `anvil_url`.
* Add `catalog_collections`.
* Extend `file_format` enum list to include `h5mu`.
* Extend `content_type` enum list to include `annotated multimodal CRISPR matrix`.
* Extend `principal_dimension` enum list to include `CRISPR guide capture`.
* Extend `principal_dimension` enum list to include `mitochondrial variants`.
* Extend `content_type` enum list to include `mitochondrial DNA heteroplasmy`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Add calculated property `workflows`.
* Remove calculated property `workflow`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.
* Add calculated property `preferred_assay_titles`
* Extend `file_format` enum list to include `rds`.
* Add calculated property `transcriptome_annotation`.
* Add calculated property `assembly`.

### Schema version 9

* Adjust `derived_manually` to have default value `False`.

### Schema verion 8

* Adjust `content_type` enum list to replace `comprehensive gene count matrix` with `kallisto single cell RNAseq output`.

### Minor changes since schema version 7

* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `content_type` enum list to include `comprehensive gene count matrix`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 22`.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.
* Extend `principal_dimension` enum list to include `spot barcode`.
* Extend `file_format` enum list to include `Robj`.
* Add `filtered`.
* Extend `secondary_dimensions` enum list to include `barcode count`.
* Extend `content_type` enum list to include `sample barcode count matrix`.
* Add `workflow`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Add `checkfiles_version`.
* Extend `secondary_dimensions` enum list to include `UMI count`.
* Extend `file_format` enum list to include `pkl`.
* Extend `secondary_dimensions` enum list to include `peak`.
* Extend `upload_status` enum list to include `validation exempted`.
* Extend `status` enum list to include `preview`.
* Update calculation of `summary`.
* Extend `file_format` enum list to include `cool`.
* Extend `file_format` enum list to include `mcool`.
* Add `derived_manually`.
* Extend `collections` enum list to include `VarChAMP`.

### Schema version 7

* Extend `secondary_dimensions` enum list to include `gene expression`.
* Extend `secondary_dimensions` enum list to include `CRISPR guide capture`.
* Extend `secondary_dimensions` enum list to include `antibody capture`.
* Change type of `secondary_dimensions` to be an array.
* Rename `dimension2` to `secondary_dimensions`.
* Rename `dimension1` to `principal_dimension`.

### Minor changes since schema version 6

* Add calculated property `assay_titles`.
* Extend `content_type` enum list to include `raw feature barcode matrix`.
* Extend `content_type` enum list to include `filtered feature barcode matrix`.
* Update calculation of `summary`.
* Add `analysis_step_version`.
* Add calculated property `input_file_for`.
* Extend `collections` enum list to include `Vista`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.2`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.3`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.4`.

### Schema version 6

* Require `derived_from` to contain at least one value.
* Require `file_format_specifications` to contain at least one value.

### Schema version 5

* Require `release_timestamp` for any objects with `released`, `archived`, or `revoked` status.

### Minor changes since schema version 4

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `hic` to `file_format`.
* Add `genomic position` to `dimension1` and `dimension2`.
* Add `release_timestamp`.
* Add `MPRAbase` to `collections`.

### Schema version 4

* Require publicly released files to have `upload_status` of `validated` or `invalidated`.

### Schema version 3

* Disallow empty strings in `description`.

### Minor changes since schema version 2

* Expand `file_format` enum list to include `tar`.

### Schema version 2

* Require a minimum of 1 item for `dbxrefs`.

### Minor changes since schema version 1

* Expand `collections` enum list to include `ClinGen`, `GREGoR`, `IGVF_catalog_beta_v0.1`, and `MaveDB`.
