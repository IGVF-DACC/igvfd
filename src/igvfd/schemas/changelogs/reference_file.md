## Changelog for *`reference_file.json`*

### Minor changes since schema version 28

* Extend `collections` enum list to include `CATlas`.

### Schema version 28

* Adjust `collections` enum list to replace `TF Perturb-seq Project` with `TF Perturb-seq`.
* Adjust `collections` enum list to replace `Benchmark` with `CRISPR Pipeline Benchmark`.
* Adjust `collections` enum list to replace `Morphic` with `MorPhiC`.
* Extend `collections` enum list to include `Collaborative Cross`.
* Extend `collections` enum list to include `F1 Mice`.
* Extend `collections` enum list to include `Founder Mice`.
* Extend `collections` enum list to include `Lipid Variant Screening`.

### Minor changes since schema version 27

* Extend `catalog_collections` enum list to include `coding_variants_proteins_proteins`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genomic_elements`.
* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `collections` enum list to include `IGVF_catalog_v1.3`.

### Schema version 27

* Remove `catalog_adapters`.
* Extend `content_type` enum list to include `transcript identifier mapping`.
* Extend `catalog_collections` enum list to include `genes_transcripts_genes`.
* Extend `catalog_collections` enum list to include `genomic_elements_genomic_elements`.
* Extend `catalog_collections` enum list to include `gene_programs`.
* Extend `catalog_collections` enum list to include `genes_gene_programs`.
* Extend `catalog_collections` enum list to include `gene_programs_gene_programs`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_biosamples`.
* Extend `catalog_collections` enum list to include `mm_variants_biosamples`.
* Extend `catalog_collections` enum list to include `mm_genomic_elements_mm_genes`.

### Minor changes since schema version 26

* Extend `transcriptome_annotation` enum list to include `GENCODE 50`.
* Extend `collections` enum list to include `10x V2F`.
* Extend `collections` enum list to include `SHARE CIRM Villages`.
* Extend `collections` enum list to include `SHARE DepMap`.
* Extend `content_type` enum list to include `cell multiplexing oligonucleotide reference`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 34`.
* Add `external_source`.
* Extend `collections` enum list to include `IGVF_catalog_v2.0`.
* Extend `content_type` enum list to include `chromosome sizes`.
* Extend `catalog_method` enum list to include `DepMap`.
* Extend `catalog_method` enum list to include `GenCC`.
* Extend `catalog_method` enum list to include `HOCOMOCO`.
* Extend `catalog_method` enum list to include `Homology`.
* Extend `catalog_method` enum list to include `TopLD`.
* Extend `catalog_method` enum list to include `ClinGen`.
* Extend `catalog_method` enum list to include `Orphanet`.
* Extend `catalog_method` enum list to include `PharmGKB`.
* Extend `catalog_collections` enum list to include `genomic_elements_phenotypes`.
* Extend `collections` enum list to include `Cross-Disorder CNVs`.
* Extend `collections` enum list to include `Coronary Artery Disease`.
* Add `version`.
* Extend `file_format` enum list to include `run`.
* Extend `content_type` enum list to include `open reading frame reference`.
* Adjust `content_type` enum list to restrict usage of `inclusion list` to admin users.

### Schema change 26

* Require `assembly` if `content_type` is `genome reference` or `genome index`.
* Require `assembly` and `transcriptome_annotation` if `content_type` is `transcriptome reference` or `transcriptome index`.

### Schema version 25

* Adjust `file_format_type` enum list to remove `mpra_starr`.

### Schema change 24

* Extend `assembly` enum list to include `129S1/SvImJ - GRCm39`.
* Extend `assembly` enum list to include `A/J - GRCm39`.
* Extend `assembly` enum list to include `NOD/ShiLtJ - GRCm39`.
* Extend `assembly` enum list to include `NZO/H1LtJ - GRCm39`.
* Extend `assembly` enum list to include `PWK/PhJ - GRCm39`.
* Extend `assembly` enum list to include `WSB/EiJ - GRCm39`.
* Adjust `assembly` enum list to replace `Cast - GRCm39` with `Cast/EiJ - GRCm39`.

### Minor changes since schema version 23

* Extend `collections` enum list to include `PD single cell multiomics`.
* Extend `collections` enum list to include `IGVF_catalog_v1.2`.
* Add calculated property `preferred_assay_slims`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.

### Schema version 23

* Adjust `catalog_method` enum list to replace `splice_QTL` with `spliceQTL`.

### Minor changes since schema version 22

* Extend `assembly` enum list to include `GRCh38, GRCm39`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 44, GENCODE M33`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 41, GENCODE M25`.
* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `catalog_method` enum list to include `caQTL`.
* Extend `collections` enum list to include `IGVF_catalog_v1.1`.
* Add `catalog_method`.
* Add `checkfiles_timestamp`.

### Schema version 22

* Adjust `content_type` enum list to include `allele specific binding`.
* Adjust `content_type` enum list to include `caQTL`.
* Adjust `content_type` enum list to include `coding variants`.
* Adjust `content_type` enum list to include `coexpression`.
* Adjust `content_type` enum list to include `element quantifications`.
* Adjust `content_type` enum list to include `element to gene interactions`.
* Adjust `content_type` enum list to include `eQTL`.
* Adjust `content_type` enum list to include `functional conservation mapping`.
* Adjust `content_type` enum list to include `gene dependency`.
* Adjust `content_type` enum list to include `gene disease links`.
* Adjust `content_type` enum list to include `genes in pathway`.
* Adjust `content_type` enum list to include `GO annotation`.
* Adjust `content_type` enum list to include `GWAS`.
* Adjust `content_type` enum list to include `linkage disequilibrium`.
* Adjust `content_type` enum list to include `motif protein mapping`.
* Adjust `content_type` enum list to include `ontology terms`.
* Adjust `content_type` enum list to include `orthologs`.
* Adjust `content_type` enum list to include `pathway hierarchy`.
* Adjust `content_type` enum list to include `pQTL`.
* Adjust `content_type` enum list to include `protein protein interactions`.
* Adjust `content_type` enum list to include `spliceQTL`.
* Adjust `content_type` enum list to include `variant disease links`.
* Adjust `content_type` enum list to include `variant drug annotations`.
* Adjust `content_type` enum list to remove `biological_context`.
* Adjust `content_type` enum list to remove `coding_variants`.
* Adjust `content_type` enum list to remove `complexes_complexes`.
* Adjust `content_type` enum list to remove `complexes_proteins`.
* Adjust `content_type` enum list to remove `complexes_terms`.
* Adjust `content_type` enum list to remove `diseases_genes`.
* Adjust `content_type` enum list to remove `elements_genes`.
* Adjust `content_type` enum list to remove `genes_genes`.
* Adjust `content_type` enum list to remove `genes_pathways`.
* Adjust `content_type` enum list to remove `genes_terms`.
* Adjust `content_type` enum list to remove `genes_transcripts`.
* Adjust `content_type` enum list to remove `go_terms_proteins`.
* Adjust `content_type` enum list to remove `motifs_proteins`.
* Adjust `content_type` enum list to remove `ontology_terms`.
* Adjust `content_type` enum list to remove `ontology_terms_ontology_terms`.
* Adjust `content_type` enum list to remove `pathways_pathways`.
* Adjust `content_type` enum list to remove `proteins_proteins`.
* Adjust `content_type` enum list to remove `genomic_elements`.
* Adjust `content_type` enum list to remove `genomic_elements_genes`.
* Adjust `content_type` enum list to remove `genomic_elements_genes_biosamples`.
* Adjust `content_type` enum list to remove `genomic_elements_genes_biosamples_donors`.
* Adjust `content_type` enum list to remove `genomic_elements_genes_biosamples_treatments_chebi`.
* Adjust `content_type` enum list to remove `genomic_elements_genes_biosamples_treatments_proteins`.
* Adjust `content_type` enum list to remove `genomic_elements_genomic_elements`.
* Adjust `content_type` enum list to remove `studies`.
* Adjust `content_type` enum list to remove `studies_variants`.
* Adjust `content_type` enum list to remove `studies_variants_phenotypes`.
* Adjust `content_type` enum list to remove `transcripts`.
* Adjust `content_type` enum list to remove `transcripts_proteins`.
* Adjust `content_type` enum list to remove `variants_coding_variants`.
* Adjust `content_type` enum list to remove `variants_diseases`.
* Adjust `content_type` enum list to remove `variants_diseases_genes`.
* Adjust `content_type` enum list to remove `variants_drugs`.
* Adjust `content_type` enum list to remove `variants_drugs_genes`.
* Adjust `content_type` enum list to remove `variants_genes`.
* Adjust `content_type` enum list to remove `variants_genes_terms`.
* Adjust `content_type` enum list to remove `variants_phenotypes`.
* Adjust `content_type` enum list to remove `variants_phenotypes_studies`.
* Adjust `content_type` enum list to remove `variants_proteins`.
* Adjust `content_type` enum list to remove `variants_proteins_terms`.
* Adjust `content_type` enum list to remove `variants_proteins_biosamples`.
* Adjust `content_type` enum list to remove `variants_proteins_phenotypes`.
* Adjust `content_type` enum list to remove `variants_genomic_elements`.
* Adjust `content_type` enum list to remove `variants_variants`.
* Adjust `content_type` enum list to remove `vector sequences`.

### Minor changes since schema version 21

* Extend `collections` enum list to include `E2G Pillar Project`.
* Extend `collections` enum list to include `Bridge Sample`.
* Add calculated property `superseded_by`.
* Add `supersedes`.
* Add `catalog_class`.
* Add `catalog_notes`.
* Adjust `content_type` enum list to restrict usage of `elements reference` to admin users.

### Schema version 21

* Adjust `content_type` enum list to replace `guide RNA sequences` with `guide RNA sequences reference`.

### Minor changes since schema version 20

* Extend `transcriptome_annotation` enum list to include `CAST_EiJ_T2T_v1_TA1`.
* Extend `transcriptome_annotation` enum list to include `C57BL_6J_T2T_v1_TA1 + M36_X`.

### Schema version 20

* Remove `external`.
* Add `externally_hosted`.
* Add `externally_hosted_url`.

### Minor changes since schema version 19

* Extend `assembly` enum list to include `C57BL_6J_T2T_v1 + GRCm39_X`.
* Extend `assembly` enum list to include `CAST_EiJ_T2T_v1`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 38`.
* Add `catalog_collections`.
* Extend `collections` enum list to include `IGVF_catalog_v1.0`.
* Add calculated property `workflows`.
* Remove calculated property `workflow`.
* Extend `collections` enum list to include `Benchmark`.
* Extend `collections` enum list to include `TF Perturb-seq Project`.
* Add calculated property `preferred_assay_titles`
* Extend `transcriptome_annotation` enum list to include `GENCODE 24`.
* Extend `file_format_type` enum list to include `mpra_element`.
* Extend `file_format_type` enum list to include `mpra_variant`.

### Schema version 19

* Adjust `derived_manually` to have default value `False`.

### Minor changes since schema version 18

* Add `preview_timestamp`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.

### Schema version 18

* Reduce `content_type` enum list to exclude `sequence barcodes`.

### Schema version 17

* Adjust `transcriptome_annotation` enum list to replace `GENCODE 28, GENCODE M17` with `GENCODE 32, GENCODE M23`.

### Minor changes since schema version 16

* Allow `controlled_access` files to be released without `anvil_url`.
* Add `catalog_adapters`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 28`.
* Extend `transcriptome_annotation` enum list to include `GENCODE M17`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 28, GENCODE M17`.
* Extend `transcriptome_annotation` enum list to include `GENCODE M25`.
* Extend `assembly` enum list to include `GRCh38, mm10`.
* Extend `assembly` enum list to include `mm10`.

### Schema version 16

* Adjust `content_type` enum list to remove `regulatory_regions`.
* Adjust `content_type` enum list to remove `regulatory_regions_genes`.
* Adjust `content_type` enum list to remove `regulatory_regions_genes_biosamples`.
* Adjust `content_type` enum list to remove `regulatory_regions_genes_biosamples_donors`.
* Adjust `content_type` enum list to remove `regulatory_regions_genes_biosamples_treatments_chebi`.
* Adjust `content_type` enum list to remove `regulatory_regions_genes_biosamples_treatments_proteins`.
* Adjust `content_type` enum list to remove `regulatory_regions_regulatory_regions`.
* Adjust `content_type` enum list to remove `variants_regulatory_regions`.
* Extend `content_type` enum list to include `genomic_elements` for admins.
* Extend `content_type` enum list to include `genomic_elements_genes` for admins.
* Extend `content_type` enum list to include `genomic_elements_genes_biosamples` for admins.
* Extend `content_type` enum list to include `genomic_elements_genes_biosamples_donors` for admins.
* Extend `content_type` enum list to include `genomic_elements_genes_biosamples_treatments_chebi` for admins.
* Extend `content_type` enum list to include `genomic_elements_genes_biosamples_treatments_proteins` for admins.
* Extend `content_type` enum list to include `genomic_elements_genomic_elements` for admins.
* Extend `content_type` enum list to include `variants_genomic_elements` for admins.

### Minor changes since schema version 15

* Extend `transcriptome_annotation` enum list to include `GENCODE 22`.
* Extend `collections` enum list to include `ACMG73`.
* Extend `collections` enum list to include `Morphic`.
* Extend `collections` enum list to include `StanfordFCC`.
* Extend `collections` enum list to include `IGVF phase 1`.
* Extend `collections` enum list to include `TOPMED Freeze 8`.
* Extend `collections` enum list to include `Williams Syndrome Research`.
* Extend `content_type` enum list to include `genome index`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 47`.
* Extend `transcriptome_annotation` enum list to include `GENCODE M36`.
* Extend `content_type` enum list to include `transcriptome index`.
* Extend `content_type` enum list to include `nascent transcriptome index`.
* Add `workflow`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.5`.
* Add `checkfiles_version`.
* Extend `upload_status` enum list to include `validation exempted`.
* Extend `status` enum list to include `preview`.
* Update calculation of `summary`.
* Extend `transcriptome_annotation` enum list to include `GENCODE 32`.

### Schema version 15

* Remove `external_id`.
* Update `dbxrefs` regex to add `ENCODE` as a namespace.

### Minor changes since schema version 14

* Extend `assembly` enum list to include `custom`.
* Add `derived_manually`.
* Extend `collections` enum list to include `VarChAMP`.
* Extend `assembly` enum list to include `Cast - GRCm39`.
* Extend `transcriptome_annotation` enum list to include `GENCODE Cast - M32`.
* Adjust `content_type` enum list to allow usage of `transcriptome reference` for all users.
* Add calculated property `assay_titles`.
* Adjust `content_type` enum list to restrict usage of `biological_context` to admin users.
* Adjust `content_type` enum list to restrict usage of `coding_variants` to admin users.
* Adjust `content_type` enum list to restrict usage of `complexes` to admin users.
* Adjust `content_type` enum list to restrict usage of `complexes_complexes` to admin users.
* Adjust `content_type` enum list to restrict usage of `complexes_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `complexes_terms` to admin users.
* Adjust `content_type` enum list to restrict usage of `diseases_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `documentation (readme)` to admin users.
* Adjust `content_type` enum list to restrict usage of `drugs` to admin users.
* Adjust `content_type` enum list to restrict usage of `elements_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `genes_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `genes_pathways` to admin users.
* Adjust `content_type` enum list to restrict usage of `genes_terms` to admin users.
* Adjust `content_type` enum list to restrict usage of `genes_transcripts` to admin users.
* Adjust `content_type` enum list to restrict usage of `go_terms_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `motifs` to admin users.
* Adjust `content_type` enum list to restrict usage of `motifs_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `ontology_terms` to admin users.
* Adjust `content_type` enum list to restrict usage of `ontology_terms_ontology_terms` to admin users.
* Adjust `content_type` enum list to restrict usage of `pathways` to admin users.
* Adjust `content_type` enum list to restrict usage of `pathways_pathways` to admin users.
* Adjust `content_type` enum list to restrict usage of `proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `proteins_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions_genes_biosamples` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions_genes_biosamples_donors` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions_genes_biosamples_treatments_chebi` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions_genes_biosamples_treatments_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `regulatory_regions_regulatory_regions` to admin users.
* Adjust `content_type` enum list to restrict usage of `studies` to admin users.
* Adjust `content_type` enum list to restrict usage of `studies_variants` to admin users.
* Adjust `content_type` enum list to restrict usage of `studies_variants_phenotypes` to admin users.
* Adjust `content_type` enum list to restrict usage of `transcriptome reference` to admin users.
* Adjust `content_type` enum list to restrict usage of `transcripts` to admin users.
* Adjust `content_type` enum list to restrict usage of `transcripts_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_coding_variants` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_diseases` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_diseases_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_drugs` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_drugs_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_genes` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_genes_terms` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_phenotypes` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_phenotypes_studies` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_proteins` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_proteins_terms` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_proteins_biosamples` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_proteins_phenotypes` to admin users.
* Adjust `content_type` enum list to restrict usage of `variants_regulatory_regions` to admin users.
* Extend `content_type` enum list to include `coding_variants`.
* Extend `content_type` enum list to include `documentation (readme)`.
* Extend `content_type` enum list to include `variants_coding_variants`.
* Extend `content_type` enum list to include `variants_diseases`.
* Extend `content_type` enum list to include `variants_diseases_genes`.
* Extend `content_type` enum list to include `variants_phenotypes`.
* Extend `content_type` enum list to include `variants_phenotypes_studies`.
* Update calculation of `summary`.
* Add `analysis_step_version`.
* Add calculated property `input_file_for`.

### Schema version 14

* Reduce `upload_status` enum list to exclude `deposited`.
* Remove `anvil_source_url`.
* Add `anvil_url`.
* Require `controlled_access`.

### Minor changes since schema version 13

* Extend `content_type` enum list to include `regulatory_regions_regulatory_regions`.
* Extend `file_format_type` enum list to include `mpra_starr`.
* Extend `collections` enum list to include `Vista`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.2`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.3`.
* Extend `collections` enum list to include `IGVF_catalog_beta_v0.4`.

### Schema version 13

* Extend `upload_status` enum list to include `deposited`.
* Add `controlled_access`.
* Add `anvil_source_url`.
* Add calculated property `anvil_destination_url`.

### Schema version 12

* Require `derived_from` to contain at least one value.
* Require `file_format_specifications` to contain at least one value.

### Minor changes since schema version 11

* Add calculated property `integrated_in`.

### Schema version 11

* Require `release_timestamp` for any objects with `released`, `archived`, or `revoked` status.

### Minor changes since schema version 10

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `elements reference` to `content_type`.
* Add `GENCODE 44`, `GENCODE 45`, `GENCODE M33`, and `GENCODE M34` to `transcriptome_annotation`.
* Add `release_timestamp`.
* Add `MPRAbase` to `collections`.
* Add `proteins_proteins`, `regulatory_regions_genes`, `regulatory_regions_genes_biosamples`, `regulatory_regions_genes_biosamples_donors`, `regulatory_regions_genes_biosamples_treatments_chebi`, `regulatory_regions_genes_biosamples_treatments_proteins`, and `variants_genes_terms` to `content_type`.
* Adjust `content_type` enum list to restrict usage of `guide RNA sequences`, `sequence barcodes`, `vector sequences` to admin users.

### Schema version 10

* Require `assembly` if `file_format` is one of `bam`, `bed`, `bedpe`, `bigWig`, `bigBed`, `bigInteract`, `tabix`, or `vcf`.

### Schema version 9

* Require publicly released files to have `upload_status` of `validated` or `invalidated`.

### Schema version 8

* Disallow empty strings in `description`.

### Schema version 7

* Add a default value for `external`.

### Minor changes since schema version 6

* Add `tsv` to `file_format`.
* Add `variants_proteins_biosamples` and `variants_proteins_phenotypes` to `content_type`.
* Add `sources`.
* Add `external`.
* Add `external_id`.

### Schema version 6

* Enable submission of GENCODE, ENSEMBL, and GRC database references to `dbxrefs`.
* Require a minimum of 1 item for `dbxrefs`.

### Schema version 5

* Add `file_format_type`.

### Minor changes since schema version 4

* Add `vcf` to `file_format`.
* Add `variants` to `content_type`.
* Add `bed`, `csv`, `dat`, `gaf`, `gds`, `obo`, `owl`, `PWM` and `xml` to `file_format`.
* Add `biological_context`, `complexes`, `complexes_complexes`, `complexes_proteins`, `complexes_terms`, `diseases_genes`, `drugs`, `elements_genes`, `genes`, `genes_genes`, `genes_pathways`, `genes_terms`, `genes_transcripts`, `go_terms_proteins`, `motifs`, `motifs_proteins`, `ontology_terms`, `ontology_terms_ontology_terms`, `pathways`, `pathways_pathways`, `proteins`, `regulatory_regions`, `studies`, `studies_variants`, `studies_variants_phenotypes`, `transcriptome reference`, `transcripts`, `transcripts_proteins`, `variants`, `variants_drugs`, `variants_drugs_genes`, `variants_genes`, `variants_proteins`, `variants_proteins_terms`, `variants_regulatory_regions`, `variants_variants` to `content_type`.
* Expand `collections` enum list to include `ClinGen`, `GREGoR`, `IGVF_catalog_beta_v0.1`, and `MaveDB`.

### Schema version 4

* Update enums in `transcriptome_annotation` to include `GENCODE` prefix.

### Schema version 3

* Rename `source` to `source_url`.
* Add `format` to `source_url`.
