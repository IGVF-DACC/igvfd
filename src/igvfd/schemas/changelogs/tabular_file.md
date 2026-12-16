## Changelog for *`tabular_file.json`*

### Minor changes since schema version 29

* Extend `content_type` enum list to include `gene trajectory assignments`.
* Extend `content_type` enum list to include `transcription factor trajectory associations`.
* Extend `content_type` enum list to include `transcription factor trajectory scores`.
* Extend `collections` enum list to include `CATlas`.
* Extend `content_type` enum list to include `haplotype eQTL`.
* Extend `content_type` enum list to include `transcription factor targets`.
* Extend `content_type` enum list to include `reporter variant accessibility effect`.

### Schema version 29

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 28

* Extend `catalog_collections` enum list to include `coding_variants_proteins_proteins`.
* Extend `content_type` enum list to include `target by target matrix`.
* Extend `content_type` enum list to include `perturbation significance matrix`.
* Extend `content_type` enum list to include `embeddings`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genomic_elements`.
* Extend `file_format` enum list to include `parquet`.
* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.

### Schema version 28

* Remove `catalog_adapters`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genes`.
* Extend `catalog_collections` enum list to include `genomic_elements_genomic_elements`.
* Extend `catalog_collections` enum list to include `gene_programs`.
* Extend `catalog_collections` enum list to include `genes_gene_programs`.
* Extend `catalog_collections` enum list to include `gene_programs_gene_programs`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_biosamples`.
* Extend `catalog_collections` enum list to include `mm_variants_biosamples`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_mm_genes`.
* Extend `content_type` enum list to include `chromatin conformation loops`.
* Extend `content_type` enum list to include `chromatin state annotation`.
* Extend `submitted_transcriptome_annotation` enum list to include `GENCODE 50`.
* Extend `content_type` enum list to include `protein-protein interaction disruption scores`.
* Extend `content_type` enum list to include `disease level protein-protein interaction score`.
* Extend `content_type` enum list to include `population level protein-protein interaction score`.

### Minor changes since schema version 27

* Extend `submitted_transcriptome_annotation` enum list to include `GENCODE 50`.
* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `file_format` enum list to include `bigInteract`.
* Extend `content_type` enum list to include `gene-disease program`.
* Extend `content_type` enum list to include `gene-disease program heritability`.
* Extend `content_type` enum list to include `variant effects on chromatin accessibility`.
* Extend `content_type` enum list to include `coldspot`.
* Extend `content_type` enum list to include `coldspot variants`.
* Extend `content_type` enum list to include `varACCESS sequence designs`.
* Extend `content_type` enum list to include `reporter element accessibility effect`.
* Extend `submitted_transcriptome_annotation` enum list to include `GENCODE 34`.
* Extend `content_type` enum list to include `selected regions for predicted signal and sequence contribution scores`.
* Extend `content_type` enum list to include `training and test regions`.
* Extend `content_type` enum list to include `counts performance metrics`.
* Extend `content_type` enum list to include `profile performance metrics`.
* Extend `content_type` enum list to include `sequence motifs instances`.
* Extend `content_type` enum list to include `pseudobulk barcode list`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.

### Schema version 27

* Adjust `content_type` enum list to replace `barcode to TF overexpression mapping` with `cell annotation with TF overexpression`.

### Minor changes since schema version 26

* Extend `content_type` enum list to include `effective spatial variability`.

### Schema version 26

* Adjust `content_type` enum list to replace `global differential expression` with `global differential expression per element`.
* Adjust `content_type` enum list to replace `local differential expression` with `local differential expression per element`.
* Adjust `content_type` enum list to replace `cis differential expression quantifications per guide` with `local differential expression per guide`.
* Adjust `content_type` enum list to replace `trans differential expression quantifications per guide` with `global differential expression per guide`.
* Adjust `content_type` enum list to replace `cis differential expression quantifications per element` with `local differential expression per element`.
* Adjust `content_type` enum list to replace `trans differential expression quantifications per element` with `global differential expression per element`.

### Minor changes since schema version 25

* Extend `content_type` enum list to include `chromatin conformation compartments`.
* Extend `content_type` enum list to include `differentially methylated regions`.
* Extend `content_type` enum list to include `methylation regions`.
* Extend `content_type` enum list to include `topologically associating domains`.
* Extend `content_type` enum list to include `spatial transcriptomics slide-level cell boundaries`.
* Extend `catalog_collections` enum list to include `genomic_elements_phenotypes`.
* Extend `content_type` enum list to include `program-program correlation`.
* Extend `content_type` enum list to include `regulator-regulator correlation`.
* Extend `content_type` enum list to include `genes in pathways`.
* Extend `content_type` enum list to include `per-cell quality report`.
* Extend `content_type` enum list to include `per-barcode quality report`.
* Extend `content_type` enum list to include `aggregated pseudobulk quality report`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.

### Schema version 25

* Adjust `content_type` enum list to remove `fold change over control`.
* Extend `content_type` enum list to include `allelic effects`.

### Schema version 24

* Adjust `content_type` enum list to replace `differential TF enrichment quantifications` with `differential open reading frame quantifications`.
* Extend `content_type` enum list to include `open reading frame quantifications`.
* Extend `content_type` enum list to include `open reading frames`.

### Schema version 23

* Adjust `content_type` enum list to remove `exclusion list regions`.

### Minor changes since schema version 22

* Extend `content_type` enum list to include `motifs`.
* Extend `content_type` enum list to include `cis differential expression quantifications per guide`.
* Extend `content_type` enum list to include `trans differential expression quantifications per guide`.
* Extend `content_type` enum list to include `cis differential expression quantifications per element`.
* Extend `content_type` enum list to include `trans differential expression quantifications per element`.
* Extend `content_type` enum list to include `motif-overlapping differential guide quantifications`.
* Extend `content_type` enum list to include `differential TF enrichment quantifications`.
* Extend `content_type` enum list to include `post-segmentation transcript and cell locations`.
* Extend `content_type` enum list to include `spatial transcriptomics cell metadata`.
* Extend `content_type` enum list to include `spatial transcriptomics slide-level transcripts`.
* Extend `content_type` enum list to include `spatial transcriptomics slide-level cell coordinates`.

### Schema version 22

* Adjust `file_format_type` enum list to remove `mpra_starr`.

### Minor changes since schema version 21

* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Extend `content_type` enum list to include `cis-trans regulatory differences`.
* Extend `content_type` enum list to include `allele specific RNA pseudobulk counts`.
* Extend `content_type` enum list to include `pseudobulk annotations`.

### Schema version 21

* Rename `assembly` to `submitted_assembly`.
* Rename `transcriptome_annotation` to `submitted_transcriptome_annotation`.
* Add calculated property `assembly`.
* Add calculated property `transcriptome_annotation`.

### Minor changes since schema version 20

* Add calculated property `preferred_assay_slims`.
* Extend `content_type` enum list to include `barcode to well mapping`.
* Add calculated property `hashtag_barcode_map_for`.
* Extend `content_type` enum list to include `predicted gene regulatory networks`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.

### Schema version 20

* Remove `cell_type_annotation`.

### Minor changes since schema version 19

* Extend `content_type` enum list to include `domain constraint`.
* Extend `content_type` enum list to include `exon constraint`.
* Extend `content_type` enum list to include `marker gene activity`.
* Extend `assembly` enum list to include `GRCh38, GRCm39`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 44, GENCODE M33`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 41, GENCODE M25`.
* Extend `content_type` enum list to include `marker genes`.
* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.
* Extend `content_type` enum list to include `chromatin contact quantifications`.
* Extend `content_type` enum list to include `methylation counts`.

### Schema version 19

* Adjust `content_type` enum list to replace `filtered global differential expressions` with `global differential expression`.
* Adjust `content_type` enum list to replace `unfiltered global differential expression` with `global differential expression`.
* Adjust `content_type` enum list to replace `unfiltered local differential expression` with `local differential expression`.

### Minor changes since schema version 18

* Add `checkfiles_timestamp`.
* Extend `content_type` enum list to include `regional constraint`.
* Extend `content_type` enum list to include `calibrated coding variant effect thresholds`.
* Extend `content_type` enum list to include `aggregated calibrated coding variant effects`.
* Extend `content_type` enum list to include `heritability enrichment`.
* Extend `content_type` enum list to include `probes track`.
* Rename calculated property `primer_design_for` to `enrichment_design_for`.
* Extend `content_type` enum list to include `co-localization scores`.
* Extend `content_type` enum list to include `per cell type enrichment scores`.
* Extend `content_type` enum list to include `exclusion list regions`.
* Extend `content_type` enum list to include `protein-protein interaction edge-perturbation score`.
* Extend `content_type` enum list to include `protein-protein interaction edgotyping score`.
* Extend `content_type` enum list to include `cell annotations`.
* Extend `content_type` enum list to include `pathogenicity validation`.
* Extend `content_type` enum list to include `protein sequences`.
* Extend `content_type` enum list to include `filtered global differential expressions`.
* Extend `content_type` enum list to include `calibrated coding variant effects`.
* Extend `content_type` enum list to include `index plate`.
* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.
* Extend `content_type` enum list to include `gene universe`.
* Add calculated property `superseded_by`.
* Add `supersedes`.
* Add `catalog_class`.
* Add `catalog_notes`.
* Extend `content_type` enum list to include `variant to cluster mapping`.
* Extend `content_type` enum list to include `individual cells profile`.
* Extend `content_type` enum list to include `normalized variants profile`.
* Extend `content_type` enum list to include `selected normalized variants profile`.
* Extend `content_type` enum list to include `protein stability fluorescence score`.
* Extend `content_type` enum list to include `DUAL-IPA score`.
* Extend `transcriptome_annotation` enum list to include `CAST_EiJ_T2T_v1_TA1`.
* Extend `transcriptome_annotation` enum list to include `C57BL_6J_T2T_v1_TA1 + M36_X`.
* Extend `content_type` enum list to include `modification state`.
* Extend `content_type` enum list to include `barcode to donor mapping`.
* Extend `assembly` enum list to include `C57BL_6J_T2T_v1 + GRCm39_X`.
* Extend `assembly` enum list to include `CAST_EiJ_T2T_v1`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 38`.
* Extend `content_type` enum list to include `spliceQTL`.
* Extend `content_type` enum list to include `eQTL`.
* Extend `content_type` enum list to include `caQTL`.
* Add `catalog_collections`.
* Extend `content_type` enum list to include `barcode to cluster mapping`.

### Schema version 18

* Adjust `content_type` enum list to replace `pipeline inputs` with `pipeline parameters`.

### Minor changes since schema version 17

* Extend `content_type` enum list to include `differential guide quantifications`.
* Add `reference_files`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Add calculated property `workflows`.
* Remove calculated property `workflow`.
* Extend `file_format` enum list to include `gvcf`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.
* Add calculated property `preferred_assay_titles`
* Extend `content_type` enum list to include `read count`.
* Extend `content_type` enum list to include `fold change of post-selection and pre-selection`.
* Extend `content_type` enum list to include `functional impact score`.
* Extend `file_format` enum list to include `bigBed`.

### Schema version 17

* Adjust `content_type` enum list to replace `variant functional predictions` with `variant functions`.
* Adjust `content_type` enum list to replace `element to gene predictions` with `element to gene interactions`.

### Minor changes since schema version 16

* Extend `content_type` enum list to include `derived barcode mapping`.
* Extend `base_modifications` enum list to include `Nm`.
* Extend `content_type` enum list to include `gene programs`.
* Extend `content_type` enum list to include `gene program regulators`.
* Extend `file_format` enum list to include `tar`.
* Extend `content_type` enum list to include `pipeline inputs`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 24`.
* Extend `file_format_type` enum list to include `mpra_element`.
* Extend `file_format_type` enum list to include `mpra_variant`.

### Schema version 16

* Adjust `derived_manually` to have default value `False`.

### Minor changes since schema version 15

* Extend `content_type` enum list to include `variant pathogenicity`.
* Add `base_modifications`.
* Extend `content_type` enum list to include `minus strand modification state`.
* Extend `content_type` enum list to include `plus strand modification state`.
* Add `preview_timestamp`.
* Extend `content_type` enum list to include `primers table`.
* Extend `content_type` enum list to include `primers track`.
* Extend `content_type` enum list to include `target transcripts`.
* Extend `content_type` enum list to include `barcode replacement`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Add calculated property `primer_design_for`.
* Extend `file_format` enum list to include `bedpe`.
* Extend `content_type` enum list to include `machine learning model features`.
* Extend `content_type` enum list to include `element to gene predictions`.

### Schema version 15

* Reduce `content_type` enum list to exclude `sequence barcodes`.

### Schema version 14

* Adjust `transcriptome_annotation` enum list to replace `GENCODE 28, GENCODE M17` with `GENCODE 32, GENCODE M23`.

### Minor changes since schema version 13

* Allow `controlled_access` files to be released without `anvil_url`.
* Extend `content_type` enum list to include `primer sequences`.
* Add `catalog_adapters`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 28`.
* Extend `transcriptome_annotation` enum list to include `GENCODE M25`.
* Extend `transcriptome_annotation` enum list to include `GENCODE M17`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 28, GENCODE M17`.
* Extend `assembly` enum list to include `hg19`.
* Extend `assembly` enum list to include `mm10`.
* Extend `assembly` enum list to include `GRCh38, mm10`.
* Extend `content_type` enum list to include `differential peak quantifications`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 22`.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 47`.
* Extend `transcriptome_annotation` enum list to include `GENCODE M36`.
* Add `filtered`.
* Add `workflow`.
* Extend `content_type` enum list to include `reporter experiment barcode`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Add `checkfiles_version`.
* Extend `content_type` enum list to include `DNA footprint scores`.
* Extend `content_type` enum list to include `cell hashing barcodes`.
* Extend `content_type` enum list to include `unfiltered local differential expression`.
* Extend `content_type` enum list to include `unfiltered global differential expression`.
* Extend `upload_status` enum list to include `validation exempted`.
* Extend `status` enum list to include `preview`.
* Extend `content_type` enum list to include `barcode onlist`.
* Update calculation of `summary`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 32`.
* Extend `content_type` enum list to include `differential chromatin contact quantifications`.
* Extend `content_type` enum list to include `variant functional predictions`.
* Extend `assembly` enum list to include `custom`.
* Extend `content_type` enum list to include `bin paired count`.

### Schema version 13

* Adjust `file_format` enum list to remove `txt`.

### Minor changes since schema version 12

* Extend `content_type` enum list to include `reporter elements`.
* Extend `content_type` enum list to include `reporter experiment`.
* Extend `content_type` enum list to include `reporter variants`.
* Extend `content_type` enum list to include `reporter genomic element effects`.
* Extend `content_type` enum list to include `reporter genomic variant effects`.
* Extend `content_type` enum list to include `differential element quantifications`.
* Add `derived_manually`.
* Adjust `file_format` enum list to restrict usage of `txt` to admin users.
* Extend `collections` enum list to include `VarChAMP`.
* Extend `content_type` enum list to include `barcode to TF overexpression mapping`.
* Extend `content_type` enum list to include `coding variant effects`.
* Extend `content_type` enum list to include `peak quantifications`.
* Extend `content_type` enum list to include `variant localization impacts`.

### Schema version 12

* Extend `content_type` enum list to include `external source data`.
* Extend `content_type` enum list to include `fragments`.
* Extend `content_type` enum list to include `gene quantifications`.
* Adjust `content_type` enum list to remove `SNP effect matrix`.

### Minor changes since schema version 11

* Extend `assembly` enum list to include `Cast - GRCm39`.
* Extend `transcriptome_annotation` enum list to include `GENCODE Cast - M32`.
* Extend `content_type` enum list to include `genes`.
* Extend `content_type` enum list to include `loci`.
* Add calculated property `assay_titles`.
* Add calculated property `barcode_map_for`.
* Extend `content_type` enum list to include `transcript quantifications`.
* Extend `content_type` enum list to include `barcode to hashtag mapping`.
* Extend `content_type` enum list to include `barcode to variant mapping`.
* Add `cell_type_annotation`.
* Extend `content_type` enum list to include `variant binding effects`.
* Extend `content_type` enum list to include `SNP effect matrix`.
* Extend `content_type` enum list to include `tissue positions`.
* Extend `content_type` enum list to include `prime editing guide RNA sequences`.
* Update calculation of `summary`.
* Extend `content_type` enum list to include `editing templates`.
* Extend `content_type` enum list to include `variants`.
* Add `analysis_step_version`.
* Add calculated property `input_file_for`.
* Extend `content_type` enum list to include `sample sort parameters`.
* Extend `content_type` enum list to include `differential gene expression quantifications`.
* Extend `content_type` enum list to include `differential transcript expression quantifications`.
* Extend `content_type` enum list to include `MPRA sequence designs`.

### Schema version 11

* Adjust `content_type` enum list to replace `fold over change control` with `fold change over control`.

### Schema version 10

* Reduce `upload_status` enum list to exclude `deposited`.
* Remove `anvil_source_url`.
* Add `anvil_url`.
* Require `controlled_access`.

### Minor changes since schema version 9

* Extend `file_format_type` enum list to include `mpra_starr`.
* Extend `collections` enum list to include `Vista`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.2`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.3`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.4`.
* Extend `content_type` enum list to include `barcode to element mapping`.

### Schema version 9

* Extend `upload_status` enum list to include `deposited`.
* Add `controlled_access`.
* Add `anvil_source_url`.
* Add calculated property `anvil_destination_url`.

### Schema version 8

* Require `derived_from` to contain at least one value.
* Require `file_format_specifications` to contain at least one value.

### Minor changes since schema version 7

* Add calculated property `integrated_in`.

### Schema version 7

* Require `release_timestamp` for any objects with `released`, `archived`, or `revoked` status.

### Minor changes since schema version 6

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.

### Schema version 6

* Add `GENCODE 44`, `GENCODE 45`, `GENCODE M33`, and `GENCODE M34` to `transcriptome_annotation`.
* Remove `hg19` and `mm10` from `assembly`.

### Minor changes since schema version 5

* Add `fold over change control`, `guide quantifications`, `protein to protein interaction score`, `variant to element mapping`, `element quantifications`, `elements reference`, and `variant effects` to `content_type`.
* Add `sequence barcodes` to `content_type`.
* Add `barcode to sample mapping` to `content_type`.
* Add `release_timestamp`.
* Add `MPRAbase` to `collections`.

### Schema version 5

* Require `assembly` if `file_format` is one of `bam`, `bed`, `bedpe`, `bigWig`, `bigBed`, `bigInteract`, `tabix`, or `vcf`.

### Schema version 4

* Require publicly released files to have `upload_status` of `validated` or `invalidated`.

### Schema version 3

* Disallow empty strings in `description`.

### Schema version 2

* Require a minimum of 1 item for `dbxrefs`.
