## Changelog for *`analysis_step.json`*

### Minor changes since schema version 17

* Extend `input_content_types` enum list to include `gene trajectory assignments`.
* Extend `output_content_types` enum list to include `gene trajectory assignments`.
* Extend `input_content_types` enum list to include `transcription factor trajectory associations`.
* Extend `output_content_types` enum list to include `transcription factor trajectory associations`.
* Extend `input_content_types` enum list to include `transcription factor trajectory scores`.
* Extend `output_content_types` enum list to include `transcription factor trajectory scores`.
* Extend `input_content_types` enum list to include `haplotype eQTL`.
* Extend `output_content_types` enum list to include `haplotype eQTL`.
* Extend `input_content_types` enum list to include `transcription factor targets`.
* Extend `output_content_types` enum list to include `transcription factor targets`.
* Extend `input_content_types` enum list to include `reporter variant accessibility effect`.
* Extend `output_content_types` enum list to include `reporter variant accessibility effect`.
* Extend `input_content_types` enum list to include `motif compendium`.
* Extend `output_content_types` enum list to include `motif compendium`.
* Extend `input_content_types` enum list to include `target by target matrix`.
* Extend `output_content_types` enum list to include `target by target matrix`.
* Extend `input_content_types` enum list to include `perturbation significance matrix`.
* Extend `output_content_types` enum list to include `perturbation significance matrix`.
* Extend `input_content_types` enum list to include `embeddings`.
* Extend `output_content_types` enum list to include `embeddings`.
* Extend `input_content_types` enum list to include `transcriptome distance matrix`.
* Extend `output_content_types` enum list to include `transcriptome distance matrix`.
* Update `aliases` regex to add `jacob-schreiber` as a namespace.
* Extend `analysis_step_types` enum list to include `motif identification`.
* Extend `analysis_step_types` enum list to include `computational model contribution`.
* Extend `input_content_types` enum list to include `transcript identifier mapping`.
* Extend `output_content_types` enum list to include `transcript identifier mapping`.
* Extend `input_content_types` enum list to include `chromatin conformation loops`.
* Extend `output_content_types` enum list to include `chromatin conformation loops`.
* Extend `input_content_types` enum list to include `chromatin state annotation`.
* Extend `output_content_types` enum list to include `chromatin state annotation`.
* Extend `analysis_step_types` enum list to include `loop calling`.
* Extend `analysis_step_types` enum list to include `chromatin compartment generation`.
* Extend `analysis_step_types` enum list to include `topologically associating domain generation`.
* Extend `input_content_types` enum list to include `protein-protein interaction disruption scores`.
* Extend `output_content_types` enum list to include `protein-protein interaction disruption scores`.
* Extend `input_content_types` enum list to include `population level protein-protein interaction score`.
* Extend `output_content_types` enum list to include `population level protein-protein interaction score`.
* Extend `input_content_types` enum list to include `disease level protein-protein interaction score`.
* Extend `output_content_types` enum list to include `disease level protein-protein interaction score`.
* Extend `input_content_types` enum list to include `cell multiplexing oligonucleotide reference`.
* Extend `output_content_types` enum list to include `cell multiplexing oligonucleotide reference`.
* Extend `input_content_types` enum list to include `cell by multiplexing oligo matrix`.
* Extend `output_content_types` enum list to include `cell by multiplexing oligo matrix`.
* Extend `input_content_types` enum list to include `cell by peak and guide matrix`.
* Extend `output_content_types` enum list to include `cell by peak and guide matrix`.
* Extend `input_content_types` enum list to include `gene-disease program`.
* Extend `output_content_types` enum list to include `gene-disease program`.
* Extend `input_content_types` enum list to include `gene-disease program heritability`.
* Extend `output_content_types` enum list to include `gene-disease program heritability`.
* Extend `input_content_types` enum list to include `variant effects on chromatin accessibility`.
* Extend `output_content_types` enum list to include `variant effects on chromatin accessibility`.
* Extend `input_content_types` enum list to include `coldspot`.
* Extend `output_content_types` enum list to include `coldspot`.
* Extend `input_content_types` enum list to include `coldspot variants`.
* Extend `output_content_types` enum list to include `coldspot variants`.
* Extend `input_content_types` enum list to include `varACCESS sequence designs`.
* Extend `output_content_types` enum list to include `varACCESS sequence designs`.
* Extend `input_content_types` enum list to include `reporter element accessibility effect`.
* Extend `output_content_types` enum list to include `reporter element accessibility effect`.
* Extend `input_content_types` enum list to include `cell by gene and peak and guide matrix`.
* Extend `output_content_types` enum list to include `cell by gene and peak and guide matrix`.
* Extend `input_content_types` enum list to include `selected regions for predicted signal and sequence contribution scores`.
* Extend `output_content_types` enum list to include `selected regions for predicted signal and sequence contribution scores`.
* Extend `input_content_types` enum list to include `training and test regions`.
* Extend `output_content_types` enum list to include `training and test regions`.
* Extend `input_content_types` enum list to include `counts performance metrics`.
* Extend `output_content_types` enum list to include `counts performance metrics`.
* Extend `input_content_types` enum list to include `profile performance metrics`.
* Extend `output_content_types` enum list to include `profile performance metrics`.
* Extend `input_content_types` enum list to include `sequence motifs`.
* Extend `output_content_types` enum list to include `sequence motifs`.
* Extend `input_content_types` enum list to include `sequence motifs instances`.
* Extend `output_content_types` enum list to include `sequence motifs instances`.
* Extend `input_content_types` enum list to include `counts sequence contribution scores`.
* Extend `output_content_types` enum list to include `counts sequence contribution scores`.
* Extend `input_content_types` enum list to include `profile sequence contribution scores`.
* Extend `output_content_types` enum list to include `profile sequence contribution scores`.
* Extend `input_content_types` enum list to include `signal profile`.
* Extend `output_content_types` enum list to include `signal profile`.
* Extend `input_content_types` enum list to include `bias-corrected signal profile`.
* Extend `output_content_types` enum list to include `bias-corrected signal profile`.
* Extend `input_content_types` enum list to include `pseudobulk barcode list`.
* Extend `output_content_types` enum list to include `pseudobulk barcode list`.

### Schema version 17

* Adjust `input_content_types` enum list to replace `barcode to TF overexpression mapping` with `cell annotation with TF overexpression`.
* Adjust `output_content_types` enum list to replace `barcode to TF overexpression mapping` with `cell annotation with TF overexpression`.

### Minor changes since schema version 16

* Extend `input_content_types` enum list to include `effective spatial variability`.
* Extend `output_content_types` enum list to include `effective spatial variability`.
* Extend `analysis_step_types` enum list to include `methylation calling`.

### Schema version 16

* Adjust `input_content_types` enum list to replace `global differential expression` with `global differential expression per element`.
* Adjust `output_content_types` enum list to replace `global differential expression` with `global differential expression per element`.
* Adjust `input_content_types` enum list to replace `local differential expression` with `local differential expression per element`.
* Adjust `output_content_types` enum list to replace `local differential expression` with `local differential expression per element`.
* Adjust `input_content_types` enum list to replace `cis differential expression quantifications per guide` with `local differential expression per guide`.
* Adjust `output_content_types` enum list to replace `cis differential expression quantifications per guide` with `local differential expression per guide`.
* Adjust `input_content_types` enum list to replace `trans differential expression quantifications per guide` with `global differential expression per guide`.
* Adjust `output_content_types` enum list to replace `trans differential expression quantifications per guide` with `global differential expression per guide`.
* Adjust `input_content_types` enum list to replace `cis differential expression quantifications per element` with `local differential expression per element`.
* Adjust `output_content_types` enum list to replace `cis differential expression quantifications per element` with `local differential expression per element`.
* Adjust `input_content_types` enum list to replace `trans differential expression quantifications per element` with `global differential expression per element`.
* Adjust `output_content_types` enum list to replace `trans differential expression quantifications per element` with `global differential expression per element`.

### Minor changes since schema version 15

* Extend `input_content_types` enum list to include `chromatin conformation compartments`.
* Extend `output_content_types` enum list to include `chromatin conformation compartments`.
* Extend `input_content_types` enum list to include `differentially methylated regions`.
* Extend `output_content_types` enum list to include `differentially methylated regions`.
* Extend `input_content_types` enum list to include `methylation regions`.
* Extend `output_content_types` enum list to include `methylation regions`.
* Extend `input_content_types` enum list to include `topologically associating domains`.
* Extend `output_content_types` enum list to include `topologically associating domains`.
* Extend `input_content_types` enum list to include `spatial transcriptomics slide-level cell boundaries`.
* Extend `output_content_types` enum list to include `spatial transcriptomics slide-level cell boundaries`.
* Extend `analysis_step_types` enum list to include `quality metrics calculation`.
* Extend `input_content_types` enum list to include `labeling splicing cell by gene matrix`.
* Extend `output_content_types` enum list to include `labeling splicing cell by gene matrix`.
* Extend `input_content_types` enum list to include `cell by gene program matrix`.
* Extend `output_content_types` enum list to include `cell by gene program matrix`.
* Extend `input_content_types` enum list to include `program-program correlation`.
* Extend `output_content_types` enum list to include `program-program correlation`.
* Extend `input_content_types` enum list to include `regulator-regulator correlation`.
* Extend `output_content_types` enum list to include `regulator-regulator correlation`.
* Extend `input_content_types` enum list to include `genes in pathways`.
* Extend `output_content_types` enum list to include `genes in pathways`.
* Extend `input_content_types` enum list to include `per-cell quality report`.
* Extend `output_content_types` enum list to include `per-cell quality report`.
* Extend `input_content_types` enum list to include `per-barcode quality report`.
* Extend `output_content_types` enum list to include `per-barcode quality report`.
* Extend `input_content_types` enum list to include `aggregated pseudobulk quality report`.
* Extend `output_content_types` enum list to include `aggregated pseudobulk quality report`.

### Schema version 15

* Adjust `input_content_types` enum list to remove `fold change over control`.
* Adjust `output_content_types` enum list to remove `fold change over control`.
* Extend `input_content_types` enum list to include `allelic effects`.
* Extend `output_content_types` enum list to include `allelic effects`.

### Minor changes since schema version 14

* Extend `input_content_types` enum list to include `ATAC-seq signal p-value`.
* Extend `output_content_types` enum list to include `ATAC-seq signal p-value`.
* Extend `input_content_types` enum list to include `ATAC-seq signal`.
* Extend `output_content_types` enum list to include `ATAC-seq signal`.
* Extend `input_content_types` enum list to include `RNA-seq signal p-value`.
* Extend `output_content_types` enum list to include `RNA-seq signal p-value`.
* Extend `input_content_types` enum list to include `RNA-seq signal`.
* Extend `output_content_types` enum list to include `RNA-seq signal`.

### Schema version 14

* Adjust `input_content_types` enum list to replace `differential TF enrichment quantifications` with `differential open reading frame quantifications`.
* Adjust `output_content_types` enum list to replace `differential TF enrichment quantifications` with `differential open reading frame quantifications`.
* Extend `input_content_types` enum list to include `open reading frame reference`.
* Extend `output_content_types` enum list to include `open reading frame reference`.
* Extend `input_content_types` enum list to include `open reading frame quantifications`.
* Extend `output_content_types` enum list to include `open reading frame quantifications`.
* Extend `input_content_types` enum list to include `open reading frames`.
* Extend `output_content_types` enum list to include `open reading frames`.

### Schema version 13

* Adjust `input_content_types` enum list to remove `exclusion list regions`.
* Adjust `output_content_types` enum list to remove `exclusion list regions`.

### Minor changes since schema version 12

* Extend `input_content_types` enum list to include `motifs`.
* Extend `output_content_types` enum list to include `motifs`.
* Extend `input_content_types` enum list to include `cis differential expression quantifications per guide`.
* Extend `output_content_types` enum list to include `cis differential expression quantifications per guide`.
* Extend `input_content_types` enum list to include `trans differential expression quantifications per guide`.
* Extend `output_content_types` enum list to include `trans differential expression quantifications per guide`.
* Extend `input_content_types` enum list to include `cis differential expression quantifications per element`.
* Extend `output_content_types` enum list to include `cis differential expression quantifications per element`.
* Extend `input_content_types` enum list to include `trans differential expression quantifications per element`.
* Extend `output_content_types` enum list to include `trans differential expression quantifications per element`.
* Extend `input_content_types` enum list to include `pipeline dashboard`.
* Extend `output_content_types` enum list to include `pipeline dashboard`.
* Extend `input_content_types` enum list to include `donor by gene matrix`.
* Extend `output_content_types` enum list to include `donor by gene matrix`.
* Extend `input_content_types` enum list to include `differential TF enrichment quantifications`.
* Extend `output_content_types` enum list to include `differential TF enrichment quantifications`.
* Extend `input_content_types` enum list to include `motif-overlapping differential guide quantifications`.
* Extend `output_content_types` enum list to include `motif-overlapping differential guide quantifications`.

### Schema version 12

* Extend `input_content_types` enum list to include `allele specific cell by gene matrix`.
* Extend `input_content_types` enum list to include `annotated cell by gene matrix`.
* Extend `input_content_types` enum list to include `annotated cell by gene and guide matrix`.
* Extend `input_content_types` enum list to include `annotated cell by guide matrix`.
* Extend `input_content_types` enum list to include `annotated cell by peak matrix`.
* Extend `input_content_types` enum list to include `cell by bin contact matrix`.
* Extend `input_content_types` enum list to include `cell by bin methylation count matrix`.
* Extend `input_content_types` enum list to include `cell by gene matrix`.
* Extend `input_content_types` enum list to include `cell by gene and guide matrix`.
* Extend `input_content_types` enum list to include `cell by gene and guide and multiplexing oligo matrix`.
* Extend `input_content_types` enum list to include `cell by gene and multiplexing oligo matrix`.
* Extend `input_content_types` enum list to include `cell by gene and peak matrix`.
* Extend `input_content_types` enum list to include `cell by guide matrix`.
* Extend `input_content_types` enum list to include `cell by peak matrix`.
* Extend `input_content_types` enum list to include `cell by position methylation count matrix`.
* Extend `input_content_types` enum list to include `cell by UMI count matrix`.
* Extend `input_content_types` enum list to include `kallisto cell by gene matrix`.
* Extend `input_content_types` enum list to include `mitochondrial variants by cell heteroplasmy matrix`.
* Extend `input_content_types` enum list to include `spot by gene matrix`.
* Adjust `input_content_types` enum list to remove `allele specific sparse gene count matrix`.
* Adjust `input_content_types` enum list to remove `annotated multimodal CRISPR matrix`.
* Adjust `input_content_types` enum list to remove `annotated sparse gene count matrix`.
* Adjust `input_content_types` enum list to remove `annotated sparse peak count matrix`.
* Adjust `input_content_types` enum list to remove `filtered feature barcode matrix`.
* Adjust `input_content_types` enum list to remove `kallisto single cell RNAseq output`.
* Adjust `input_content_types` enum list to remove `methylation count matrix`.
* Adjust `input_content_types` enum list to remove `mitochondrial DNA heteroplasmy`.
* Adjust `input_content_types` enum list to remove `raw feature barcode matrix`.
* Adjust `input_content_types` enum list to remove `sample barcode count matrix`.
* Adjust `input_content_types` enum list to remove `sparse gene count matrix`.
* Adjust `input_content_types` enum list to remove `sparse peak count matrix`.
* Adjust `input_content_types` enum list to remove `sparse transcript count matrix`.
* Adjust `input_content_types` enum list to remove `transcriptome annotations`.
* Extend `output_content_types` enum list to include `allele specific cell by gene matrix`.
* Extend `output_content_types` enum list to include `annotated cell by gene matrix`.
* Extend `output_content_types` enum list to include `annotated cell by gene and guide matrix`.
* Extend `output_content_types` enum list to include `annotated cell by guide matrix`.
* Extend `output_content_types` enum list to include `annotated cell by peak matrix`.
* Extend `output_content_types` enum list to include `cell by bin contact matrix`.
* Extend `output_content_types` enum list to include `cell by bin methylation count matrix`.
* Extend `output_content_types` enum list to include `cell by gene matrix`.
* Extend `output_content_types` enum list to include `cell by gene and guide matrix`.
* Extend `output_content_types` enum list to include `cell by gene and guide and multiplexing oligo matrix`.
* Extend `output_content_types` enum list to include `cell by gene and multiplexing oligo matrix`.
* Extend `output_content_types` enum list to include `cell by gene and peak matrix`.
* Extend `output_content_types` enum list to include `cell by guide matrix`.
* Extend `output_content_types` enum list to include `cell by peak matrix`.
* Extend `output_content_types` enum list to include `cell by position methylation count matrix`.
* Extend `output_content_types` enum list to include `cell by UMI count matrix`.
* Extend `output_content_types` enum list to include `kallisto cell by gene matrix`.
* Extend `output_content_types` enum list to include `mitochondrial variants by cell heteroplasmy matrix`.
* Extend `output_content_types` enum list to include `spot by gene matrix`.
* Adjust `output_content_types` enum list to remove `allele specific sparse gene count matrix`.
* Adjust `output_content_types` enum list to remove `annotated multimodal CRISPR matrix`.
* Adjust `output_content_types` enum list to remove `annotated sparse gene count matrix`.
* Adjust `output_content_types` enum list to remove `annotated sparse peak count matrix`.
* Adjust `output_content_types` enum list to remove `filtered feature barcode matrix`.
* Adjust `output_content_types` enum list to remove `kallisto single cell RNAseq output`.
* Adjust `output_content_types` enum list to remove `methylation count matrix`.
* Adjust `output_content_types` enum list to remove `mitochondrial DNA heteroplasmy`.
* Adjust `output_content_types` enum list to remove `raw feature barcode matrix`.
* Adjust `output_content_types` enum list to remove `sample barcode count matrix`.
* Adjust `output_content_types` enum list to remove `sparse gene count matrix`.
* Adjust `output_content_types` enum list to remove `sparse peak count matrix`.
* Adjust `output_content_types` enum list to remove `sparse transcript count matrix`.
* Adjust `output_content_types` enum list to remove `transcriptome annotations`.

### Minor changes since schema version 11

* Extend `input_content_types` enum list to include `raw field of view images`.
* Extend `output_content_types` enum list to include `raw field of view images`.
* Extend `input_content_types` enum list to include `post-segmentation transcript and cell locations`.
* Extend `output_content_types` enum list to include `post-segmentation transcript and cell locations`.
* Extend `input_content_types` enum list to include `spatial transcriptomics cell metadata`.
* Extend `output_content_types` enum list to include `spatial transcriptomics cell metadata`.
* Extend `input_content_types` enum list to include `spatial transcriptomics slide-level transcripts`.
* Extend `output_content_types` enum list to include `spatial transcriptomics slide-level transcripts`.
* Extend `input_content_types` enum list to include `spatial transcriptomics slide-level cell coordinates`.
* Extend `output_content_types` enum list to include `spatial transcriptomics slide-level cell coordinates`.
* Extend `analysis_step_types` enum list to include `cis-trans classification`.
* Extend `input_content_types` enum list to include `cis-trans regulatory differences`.
* Extend `output_content_types` enum list to include `cis-trans regulatory differences`.
* Extend `input_content_types` enum list to include `allele specific RNA pseudobulk counts`.
* Extend `output_content_types` enum list to include `allele specific RNA pseudobulk counts`.
* Extend `input_content_types` enum list to include `pseudobulk annotations`.
* Extend `output_content_types` enum list to include `pseudobulk annotations`.
* Extend `input_content_types` enum list to include `barcode to well mapping`.
* Extend `output_content_types` enum list to include `barcode to well mapping`.
* Extend `input_content_types` enum list to include `predicted gene regulatory networks`.
* Extend `output_content_types` enum list to include `predicted gene regulatory networks`.
* Update `aliases` regex to add `hongbo-liu` as a namespace.
* Extend `input_content_types` enum list to include `domain constraint`.
* Extend `output_content_types` enum list to include `domain constraint`.
* Extend `input_content_types` enum list to include `exon constraint`.
* Extend `output_content_types` enum list to include `exon constraint`.
* Extend `input_content_types` enum list to include `marker gene activity`.
* Extend `output_content_types` enum list to include `marker gene activity`.
* Extend `input_content_types` enum list to include `marker genes`.
* Extend `output_content_types` enum list to include `marker genes`.
* Extend `analysis_step_types` enum list to include `pseudobulking`.
* Update `aliases` regex to add `yang-li` as a namespace.
* Extend `input_content_types` enum list to include `allele specific sparse gene count matrix`.
* Extend `output_content_types` enum list to include `allele specific sparse gene count matrix`.
* Extend `analysis_step_types` enum list to include `cell annotation`.
* Extend `analysis_step_types` enum list to include `variant calling`.
* Extend `input_content_types` enum list to include `chromatin contact quantifications`.
* Extend `output_content_types` enum list to include `chromatin contact quantifications`.
* Extend `input_content_types` enum list to include `methylation counts`.
* Extend `output_content_types` enum list to include `methylation counts`.
* Extend `input_content_types` enum list to include `methylation count matrix`.
* Extend `output_content_types` enum list to include `methylation count matrix`.

### Schema version 11

* Adjust `output_content_types` enum list to replace `filtered global differential expressions` with `global differential expression`.
* Adjust `input_content_types` enum list to replace `filtered global differential expressions` with `global differential expression`.
* Adjust `output_content_types` enum list to replace `unfiltered global differential expression` with `global differential expression`.
* Adjust `input_content_types` enum list to replace `unfiltered global differential expression` with `global differential expression`.
* Adjust `output_content_types` enum list to replace `unfiltered local differential expression` with `local differential expression`.
* Adjust `input_content_types` enum list to replace `unfiltered local differential expression` with `local differential expression`.

### Schema version 10

* Extend `input_content_types` enum list to include `allele specific binding`.
* Extend `output_content_types` enum list to include `allele specific binding`.
* Extend `input_content_types` enum list to include `coding variants`.
* Extend `output_content_types` enum list to include `coding variants`.
* Extend `input_content_types` enum list to include `coexpression`.
* Extend `output_content_types` enum list to include `coexpression`.
* Extend `input_content_types` enum list to include `functional conservation mapping`.
* Extend `output_content_types` enum list to include `functional conservation mapping`.
* Extend `input_content_types` enum list to include `gene dependency`.
* Extend `output_content_types` enum list to include `gene dependency`.
* Extend `input_content_types` enum list to include `gene disease links`.
* Extend `output_content_types` enum list to include `gene disease links`.
* Extend `input_content_types` enum list to include `genes in pathway`.
* Extend `output_content_types` enum list to include `genes in pathway`.
* Extend `input_content_types` enum list to include `GO annotation`.
* Extend `output_content_types` enum list to include `GO annotation`.
* Extend `input_content_types` enum list to include `GWAS`.
* Extend `output_content_types` enum list to include `GWAS`.
* Extend `input_content_types` enum list to include `linkage disequilibrium`.
* Extend `output_content_types` enum list to include `linkage disequilibrium`.
* Extend `input_content_types` enum list to include `motif protein mapping`.
* Extend `output_content_types` enum list to include `motif protein mapping`.
* Extend `input_content_types` enum list to include `ontology terms`.
* Extend `output_content_types` enum list to include `ontology terms`.
* Extend `input_content_types` enum list to include `orthologs`.
* Extend `output_content_types` enum list to include `orthologs`.
* Extend `input_content_types` enum list to include `pathway hierarchy`.
* Extend `output_content_types` enum list to include `pathway hierarchy`.
* Extend `input_content_types` enum list to include `pQTL`.
* Extend `output_content_types` enum list to include `pQTL`.
* Extend `input_content_types` enum list to include `protein protein interactions`.
* Extend `output_content_types` enum list to include `protein protein interactions`.
* Extend `input_content_types` enum list to include `variant disease links`.
* Extend `output_content_types` enum list to include `variant disease links`.
* Extend `input_content_types` enum list to include `variant drug annotations`.
* Extend `output_content_types` enum list to include `variant drug annotations`.
* Adjust `input_content_types` enum list to remove `biological_context`.
* Adjust `output_content_types` enum list to remove `biological_context`.
* Adjust `input_content_types` enum list to remove `coding_variants`.
* Adjust `output_content_types` enum list to remove `coding_variants`.
* Adjust `input_content_types` enum list to remove `complexes_complexes`.
* Adjust `output_content_types` enum list to remove `complexes_complexes`.
* Adjust `input_content_types` enum list to remove `complexes_proteins`.
* Adjust `output_content_types` enum list to remove `complexes_proteins`.
* Adjust `input_content_types` enum list to remove `complexes_terms`.
* Adjust `output_content_types` enum list to remove `complexes_terms`.
* Adjust `input_content_types` enum list to remove `diseases_genes`.
* Adjust `output_content_types` enum list to remove `diseases_genes`.
* Adjust `input_content_types` enum list to remove `elements_genes`.
* Adjust `output_content_types` enum list to remove `elements_genes`.
* Adjust `input_content_types` enum list to remove `genes_genes`.
* Adjust `output_content_types` enum list to remove `genes_genes`.
* Adjust `input_content_types` enum list to remove `genes_pathways`.
* Adjust `output_content_types` enum list to remove `genes_pathways`.
* Adjust `input_content_types` enum list to remove `genes_terms`.
* Adjust `output_content_types` enum list to remove `genes_terms`.
* Adjust `input_content_types` enum list to remove `genes_transcripts`.
* Adjust `output_content_types` enum list to remove `genes_transcripts`.
* Adjust `input_content_types` enum list to remove `go_terms_proteins`.
* Adjust `output_content_types` enum list to remove `go_terms_proteins`.
* Adjust `input_content_types` enum list to remove `motifs_proteins`.
* Adjust `output_content_types` enum list to remove `motifs_proteins`.
* Adjust `input_content_types` enum list to remove `ontology_terms`.
* Adjust `output_content_types` enum list to remove `ontology_terms`.
* Adjust `input_content_types` enum list to remove `ontology_terms_ontology_terms`.
* Adjust `output_content_types` enum list to remove `ontology_terms_ontology_terms`.
* Adjust `input_content_types` enum list to remove `pathways_pathways`.
* Adjust `output_content_types` enum list to remove `pathways_pathways`.
* Adjust `input_content_types` enum list to remove `proteins_proteins`.
* Adjust `output_content_types` enum list to remove `proteins_proteins`.
* Adjust `input_content_types` enum list to remove `genomic_elements`.
* Adjust `output_content_types` enum list to remove `genomic_elements`.
* Adjust `input_content_types` enum list to remove `genomic_elements_genes`.
* Adjust `output_content_types` enum list to remove `genomic_elements_genes`.
* Adjust `input_content_types` enum list to remove `genomic_elements_genes_biosamples`.
* Adjust `output_content_types` enum list to remove `genomic_elements_genes_biosamples`.
* Adjust `input_content_types` enum list to remove `genomic_elements_genes_biosamples_donors`.
* Adjust `output_content_types` enum list to remove `genomic_elements_genes_biosamples_donors`.
* Adjust `input_content_types` enum list to remove `genomic_elements_genes_biosamples_treatments_chebi`.
* Adjust `output_content_types` enum list to remove `genomic_elements_genes_biosamples_treatments_chebi`.
* Adjust `input_content_types` enum list to remove `genomic_elements_genes_biosamples_treatments_proteins`.
* Adjust `output_content_types` enum list to remove `genomic_elements_genes_biosamples_treatments_proteins`.
* Adjust `input_content_types` enum list to remove `genomic_elements_genomic_elements`.
* Adjust `output_content_types` enum list to remove `genomic_elements_genomic_elements`.
* Adjust `input_content_types` enum list to remove `studies`.
* Adjust `output_content_types` enum list to remove `studies`.
* Adjust `input_content_types` enum list to remove `studies_variants`.
* Adjust `output_content_types` enum list to remove `studies_variants`.
* Adjust `input_content_types` enum list to remove `studies_variants_phenotypes`.
* Adjust `output_content_types` enum list to remove `studies_variants_phenotypes`.
* Adjust `input_content_types` enum list to remove `transcripts`.
* Adjust `output_content_types` enum list to remove `transcripts`.
* Adjust `input_content_types` enum list to remove `transcripts_proteins`.
* Adjust `output_content_types` enum list to remove `transcripts_proteins`.
* Adjust `input_content_types` enum list to remove `variants_coding_variants`.
* Adjust `output_content_types` enum list to remove `variants_coding_variants`.
* Adjust `input_content_types` enum list to remove `variants_diseases`.
* Adjust `output_content_types` enum list to remove `variants_diseases`.
* Adjust `input_content_types` enum list to remove `variants_diseases_genes`.
* Adjust `output_content_types` enum list to remove `variants_diseases_genes`.
* Adjust `input_content_types` enum list to remove `variants_drugs`.
* Adjust `output_content_types` enum list to remove `variants_drugs`.
* Adjust `input_content_types` enum list to remove `variants_drugs_genes`.
* Adjust `output_content_types` enum list to remove `variants_drugs_genes`.
* Adjust `input_content_types` enum list to remove `variants_genes`.
* Adjust `output_content_types` enum list to remove `variants_genes`.
* Adjust `input_content_types` enum list to remove `variants_genes_terms`.
* Adjust `output_content_types` enum list to remove `variants_genes_terms`.
* Adjust `input_content_types` enum list to remove `variants_phenotypes`.
* Adjust `output_content_types` enum list to remove `variants_phenotypes`.
* Adjust `input_content_types` enum list to remove `variants_phenotypes_studies`.
* Adjust `output_content_types` enum list to remove `variants_phenotypes_studies`.
* Adjust `input_content_types` enum list to remove `variants_proteins`.
* Adjust `output_content_types` enum list to remove `variants_proteins`.
* Adjust `input_content_types` enum list to remove `variants_proteins_terms`.
* Adjust `output_content_types` enum list to remove `variants_proteins_terms`.
* Adjust `input_content_types` enum list to remove `variants_proteins_biosamples`.
* Adjust `output_content_types` enum list to remove `variants_proteins_biosamples`.
* Adjust `input_content_types` enum list to remove `variants_proteins_phenotypes`.
* Adjust `output_content_types` enum list to remove `variants_proteins_phenotypes`.
* Adjust `input_content_types` enum list to remove `variants_genomic_elements`.
* Adjust `output_content_types` enum list to remove `variants_genomic_elements`.
* Adjust `input_content_types` enum list to remove `variants_variants`.
* Adjust `output_content_types` enum list to remove `variants_variants`.
* Adjust `input_content_types` enum list to remove `vector sequences`.
* Adjust `output_content_types` enum list to remove `vector sequences`.

### Minor changes since schema version 9

* Extend `input_content_types` enum list to include `regional constraint`.
* Extend `output_content_types` enum list to include `regional constraint`.
* Extend `input_content_types` enum list to include `calibrated coding variant effect thresholds`.
* Extend `output_content_types` enum list to include `calibrated coding variant effect thresholds`.
* Extend `input_content_types` enum list to include `aggregated calibrated coding variant effects`.
* Extend `output_content_types` enum list to include `aggregated calibrated coding variant effects`.
* Extend `input_content_types` enum list to include `heritability enrichment`.
* Extend `output_content_types` enum list to include `heritability enrichment`.
* Extend `input_content_types` enum list to include `probes track`.
* Extend `output_content_types` enum list to include `probes track`.
* Extend `input_content_types` enum list to include `co-localization scores`.
* Extend `input_content_types` enum list to include `per cell type enrichment scores`.
* Extend `output_content_types` enum list to include `co-localization scores`.
* Extend `output_content_types` enum list to include `per cell type enrichment scores`.
* Extend `input_content_types` enum list to include `exclusion list regions`.
* Extend `output_content_types` enum list to include `exclusion list regions`.
* Extend `input_content_types` enum list to include `protein-protein interaction edge-perturbation score`.
* Extend `input_content_types` enum list to include `protein-protein interaction edgotyping score`.
* Extend `output_content_types` enum list to include `protein-protein interaction edge-perturbation score`.
* Extend `output_content_types` enum list to include `protein-protein interaction edgotyping score`.
* Extend `input_content_types` enum list to include `cell annotations`.
* Extend `output_content_types` enum list to include `cell annotations`.
* Extend `input_content_types` enum list to include `annotated sparse peak count matrix`.
* Extend `output_content_types` enum list to include `annotated sparse peak count matrix`.
* Extend `input_content_types` enum list to include `annotated sparse gene count matrix`.
* Extend `output_content_types` enum list to include `annotated sparse gene count matrix`.
* Extend `input_content_types` enum list to include `pathogenicity validation`.
* Extend `output_content_types` enum list to include `pathogenicity validation`.
* Extend `input_content_types` enum list to include `protein sequences`.
* Extend `output_content_types` enum list to include `protein sequences`.
* Extend `input_content_types` enum list to include `filtered global differential expressions`.
* Extend `output_content_types` enum list to include `filtered global differential expressions`.
* Extend `input_content_types` enum list to include `calibrated coding variant effects`.
* Extend `output_content_types` enum list to include `calibrated coding variant effects`.
* Extend `analysis_step_types` enum list to include `calibration`.
* Extend `output_content_types` enum list to include `index plate`.
* Extend `input_content_types` enum list to include `index plate`.
* Extend `analysis_step_types` enum list to include `logistic regression`.
* Extend `output_content_types` enum list to include `gene universe`.
* Extend `input_content_types` enum list to include `gene universe`.
* Extend `analysis_step_types` enum list to include `UMAP embedding`.
* Extend `analysis_step_types` enum list to include `cell profiling`.
* Extend `analysis_step_types` enum list to include `image analysis`.
* Extend `output_content_types` enum list to include `UMAP plot`.
* Extend `input_content_types` enum list to include `UMAP plot`.
* Extend `output_content_types` enum list to include `DUAL-IPA score`.
* Extend `input_content_types` enum list to include `DUAL-IPA score`.
* Extend `output_content_types` enum list to include `protein stability fluorescence score`.
* Extend `input_content_types` enum list to include `protein stability fluorescence score`.
* Extend `output_content_types` enum list to include `selected normalized variants profile`.
* Extend `input_content_types` enum list to include `selected normalized variants profile`.
* Extend `output_content_types` enum list to include `normalized variants profile`.
* Extend `input_content_types` enum list to include `normalized variants profile`.
* Extend `output_content_types` enum list to include `individual cells profile`.
* Extend `input_content_types` enum list to include `individual cells profile`.
* Extend `output_content_types` enum list to include `variant to cluster mapping`.
* Extend `input_content_types` enum list to include `variant to cluster mapping`.
* Extend `output_content_types` enum list to include `modification state`.
* Extend `input_content_types` enum list to include `modification state`.
* Extend `output_content_types` enum list to include `barcode to donor mapping`.
* Extend `input_content_types` enum list to include `barcode to donor mapping`.
* Extend `output_content_types` enum list to include `spliceQTL`.
* Extend `input_content_types` enum list to include `spliceQTL`.
* Extend `output_content_types` enum list to include `eQTL`.
* Extend `input_content_types` enum list to include `eQTL`.
* Extend `output_content_types` enum list to include `caQTL`.
* Extend `input_content_types` enum list to include `caQTL`.
* Extend `output_content_types` enum list to include `neural network architecture and edge weights`.
* Extend `input_content_types` enum list to include `neural network architecture and edge weights`.
* Extend `output_content_types` enum list to include `barcode to cluster mapping`.
* Extend `input_content_types` enum list to include `barcode to cluster mapping`.
* Extend `output_content_types` enum list to include `annotated multimodal CRISPR matrix`.
* Extend `input_content_types` enum list to include `annotated multimodal CRISPR matrix`.
* Extend `output_content_types` enum list to include `differential guide quantifications`.
* Extend `input_content_types` enum list to include `differential guide quantifications`.
* Extend `output_content_types` enum list to include `mitochondrial DNA heteroplasmy`.
* Extend `input_content_types` enum list to include `mitochondrial DNA heteroplasmy`.
* Extend `analysis_step_types` enum list to include `heteroplasmy ratio determination`.

### Schema version 9

* Remove `workflow`.

### Minor changes since schema version 8

* Extend `output_content_types` enum list to include `covariance matrix`.
* Extend `input_content_types` enum list to include `covariance matrix`.

### Schema version 8

* Adjust `output_content_types` enum list to replace `variant functional predictions` with `variant functions`.
* Adjust `input_content_types` enum list to replace `variant functional predictions` with `variant functions`.
* Adjust `output_content_types` enum list to replace `element to gene predictions` with `element to gene interactions`.
* Adjust `input_content_types` enum list to replace `element to gene predictions` with `element to gene interactions`.

### Minor changes since schema version 7

* Extend `output_content_types` enum list to include `pipeline inputs`.
* Extend `input_content_types` enum list to include `pipeline inputs`.
* Extend `output_content_types` enum list to include `alignments with modifications`.
* Extend `input_content_types` enum list to include `alignments with modifications`.
* Extend `output_content_types` enum list to include `minus strand modification state`.
* Extend `input_content_types` enum list to include `minus strand modification state`.
* Extend `output_content_types` enum list to include `plus strand modification state`.
* Extend `input_content_types` enum list to include `plus strand modification state`.
* Extend `analysis_step_types` enum list to include `modification calling`.
* Extend `analysis_step_types` enum list to include `modification site annotation`.

### Schema version 7

* Adjust `output_content_types` enum list to replace `comprehensive gene count matrix` with `kallisto single cell RNAseq output`.
* Adjust `input_content_types` enum list to replace `comprehensive gene count matrix` with `kallisto single cell RNAseq output`.

### Minor changes since schema version 6

* Add `preview_timestamp`.
* Extend `output_content_types` enum list to include `primers table`.
* Extend `input_content_types` enum list to include `primers table`.
* Extend `output_content_types` enum list to include `primers track`.
* Extend `input_content_types` enum list to include `primers track`.
* Extend `output_content_types` enum list to include `target transcripts`.
* Extend `input_content_types` enum list to include `target transcripts`.
* Extend `output_content_types` enum list to include `barcode replacement`.
* Extend `input_content_types` enum list to include `barcode replacement`.
* Update `aliases` regex to add `igvf-dacc-processing-pipeline` as a namespace.
* Update `aliases` regex to add `steven-gazal` as a namespace.
* Update `aliases` regex to add `katie-pollard` as a namespace.
* Update `aliases` regex to add `kushal-dey` as a namespace.
* Update `aliases` regex to add `stephen-yi` as a namespace.
* Extend `output_content_types` enum list to include `methylated reads`.
* Extend `input_content_types` enum list to include `methylated reads`.
* Extend `analysis_step_types` enum list to include `custom genome assembly`.
* Extend `output_content_types` enum list to include `comprehensive gene count matrix`.
* Extend `input_content_types` enum list to include `comprehensive gene count matrix`.
* Extend `analysis_step_types` enum list to include `barcode correction`.

### Schema version 6

* Reduce `input_content_types` enum list to exclude `sequence barcodes`.
* Reduce `output_content_types` enum list to exclude `sequence barcodes`.

### Minor changes since schema version 5

* Extend `input_content_types` enum list to include `machine learning model features`.
* Extend `output_content_types` enum list to include `machine learning model features`.
* Extend `input_content_types` enum list to include `feature weights`.
* Extend `output_content_types` enum list to include `feature weights`.
* Extend `input_content_types` enum list to include `element to gene predictions`.
* Extend `output_content_types` enum list to include `element to gene predictions`.
* Extend `input_content_types` enum list to include `primer sequences`.
* Extend `output_content_types` enum list to include `primer sequences`.
* Extend `input_content_types` enum list to include `index`.
* Extend `output_content_types` enum list to include `index`.
* Extend `input_content_types` enum list to include `differential peak quantifications`.
* Extend `output_content_types` enum list to include `differential peak quantifications`.
* Extend `input_content_types` enum list to include `protein language model`.
* Extend `output_content_types` enum list to include `protein language model`.
* Extend `input_content_types` enum list to include `genome index`.
* Extend `output_content_types` enum list to include `genome index`.
* Extend `analysis_step_types` enum list to include `genome index generation`.
* Extend `output_content_types` enum list to include `nascent transcriptome index`.
* Extend `input_content_types` enum list to include `nascent transcriptome index`.
* Extend `output_content_types` enum list to include `transcriptome index`.
* Extend `input_content_types` enum list to include `transcriptome index`.
* Extend `analysis_step_types` enum list to include `transcriptome index generation`.
* Extend `analysis_step_types` enum list to include `computational model training`.
* Extend `analysis_step_types` enum list to include `computational model prediction`.
* Extend `output_content_types` enum list to include `sample barcode count matrix`.
* Extend `input_content_types` enum list to include `sample barcode count matrix`.
* Extend `output_content_types` enum list to include `neural network architecture`.
* Extend `input_content_types` enum list to include `neural network architecture`.
* Extend `analysis_step_types` enum list to include `read trimming`.
* Extend `analysis_step_types` enum list to include `fastq concatenation`.
* Extend `analysis_step_types` enum list to include `fragment generation`.
* Extend `analysis_step_types` enum list to include `UMI deduplication`.
* Extend `analysis_step_types` enum list to include `matrix generation`.
* Extend `output_content_types` enum list to include `DNA footprint scores`.
* Extend `input_content_types` enum list to include `DNA footprint scores`.
* Extend `output_content_types` enum list to include `sequence attributes`.
* Extend `input_content_types` enum list to include `sequence attributes`.
* Extend `output_content_types` enum list to include `TF binding scores`.
* Extend `input_content_types` enum list to include `TF binding scores`.
* Extend `output_content_types` enum list to include `cell hashing barcodes`.
* Extend `input_content_types` enum list to include `cell hashing barcodes`.
* Extend `output_content_types` enum list to include `unfiltered local differential expression`.
* Extend `input_content_types` enum list to include `unfiltered local differential expression`.
* Extend `output_content_types` enum list to include `unfiltered global differential expression`.
* Extend `input_content_types` enum list to include `unfiltered global differential expression`.
* Extend `analysis_step_types` enum list to include `differential expression analysis`.
* Extend `analysis_step_types` enum list to include `demultiplexing`.
* Extend `analysis_step_types` enum list to include `cell to feature barcode mapping`.
* Extend `analysis_step_types` enum list to include `UMI quantification`.
* Extend `analysis_step_types` enum list to include `barcode counting`.
* Extend `status` enum list to include `preview`.
* Extend `output_content_types` enum list to include `barcode onlist`.
* Extend `input_content_types` enum list to include `barcode onlist`.
* Extend `output_content_types` enum list to include `differential chromatin contact quantifications`.
* Extend `input_content_types` enum list to include `differential chromatin contact quantifications`.
* Extend `output_content_types` enum list to include `variant functional predictions`.
* Extend `input_content_types` enum list to include `variant functional predictions`.
* Extend `output_content_types` enum list to include `bin paired count`.
* Extend `input_content_types` enum list to include `bin paired count`.
* Extend `analysis_step_types` enum list to include `base calling`.
* Add calculated property `analysis_step_versions`.
* Extend `output_content_types` enum list to include `reporter elements`.
* Extend `input_content_types` enum list to include `reporter elements`.
* Extend `output_content_types` enum list to include `reporter experiment`.
* Extend `input_content_types` enum list to include `reporter experiment`.
* Extend `output_content_types` enum list to include `reporter variants`.
* Extend `input_content_types` enum list to include `reporter variants`.
* Extend `output_content_types` enum list to include `reporter genomic element effects`.
* Extend `input_content_types` enum list to include `reporter genomic element effects `.
* Extend `output_content_types` enum list to include `reporter genomic variant effects`.
* Extend `input_content_types` enum list to include `reporter genomic variant effects`.
* Extend `input_content_types` enum list to include `differential element quantifications`.
* Extend `output_content_types` enum list to include `differential element quantifications`.
* Extend `input_content_types` enum list to include `model parameters`.
* Extend `output_content_types` enum list to include `model parameters`.
* Extend `analysis_step_types` enum list to include `counts normalization`.
* Extend `input_content_types` enum list to include `barcode to TF overexpression mapping`.
* Extend `output_content_types` enum list to include `barcode to TF overexpression mapping`.
* Extend `input_content_types` enum list to include `coding variant effects`.
* Extend `output_content_types` enum list to include `coding variant effects`.
* Extend `input_content_types` enum list to include `peak quantifications`.
* Extend `output_content_types` enum list to include `peak quantifications`.
* Extend `input_content_types` enum list to include `variant localization impacts`.
* Extend `output_content_types` enum list to include `variant localization impacts`.
* Extend `input_content_types` enum list to include `external source data`.
* Extend `input_content_types` enum list to include `fragments`.
* Extend `input_content_types` enum list to include `gene quantifications`.
* Extend `output_content_types` enum list to include `external source data`.
* Extend `output_content_types` enum list to include `fragments`.
* Extend `output_content_types` enum list to include `gene quantifications`.
* Extend `input_content_types` enum list to include `genes`.
* Extend `input_content_types` enum list to include `loci`.
* Extend `output_content_types` enum list to include `genes`.
* Extend `output_content_types` enum list to include `loci`.
* Extend `input_content_types` enum list to include `transcript quantifications`.
* Extend `input_content_types` enum list to include `barcode to hashtag mapping`.
* Extend `input_content_types` enum list to include `barcode to variant mapping`.
* Extend `output_content_types` enum list to include `transcript quantifications`.
* Extend `output_content_types` enum list to include `barcode to hashtag mapping`.
* Extend `output_content_types` enum list to include `barcode to variant mapping`.
* Extend `analysis_step_types` enum list to include `barcode mapping generation`.
* Extend `analysis_step_types` enum list to include `filtering`.
* Extend `analysis_step_types` enum list to include `interaction calling`.
* Extend `analysis_step_types` enum list to include `merging`.
* Extend `analysis_step_types` enum list to include `peak calling`.
* Extend `analysis_step_types` enum list to include `quantification`.
* Extend `analysis_step_types` enum list to include `signal normalization`.
* Extend `analysis_step_types` enum list to include `spatial feature detection`.
* Extend `analysis_step_types` enum list to include `variant annotation`.
* Extend `input_content_types` enum list to include `peaks`.
* Extend `input_content_types` enum list to include `detected tissue`.
* Extend `input_content_types` enum list to include `low resolution tissue`.
* Extend `input_content_types` enum list to include `high resolution tissue`.
* Extend `input_content_types` enum list to include `fiducial alignment`.
* Extend `input_content_types` enum list to include `edge weights`.
* Extend `input_content_types` enum list to include `graph structure`.
* Extend `input_content_types` enum list to include `position weight matrix`.
* Extend `input_content_types` enum list to include `barcode to element mapping`.
* Extend `input_content_types` enum list to include `barcode to sample mapping`.
* Extend `input_content_types` enum list to include `differential gene expression quantifications`.
* Extend `input_content_types` enum list to include `differential transcript expression quantifications`.
* Extend `input_content_types` enum list to include `editing templates`.
* Extend `input_content_types` enum list to include `element quantifications`.
* Extend `input_content_types` enum list to include `elements reference`.
* Extend `input_content_types` enum list to include `fold change over control`.
* Extend `input_content_types` enum list to include `guide quantifications`.
* Extend `input_content_types` enum list to include `guide RNA sequences`.
* Extend `input_content_types` enum list to include `MPRA sequence designs`.
* Extend `input_content_types` enum list to include `prime editing guide RNA sequences`.
* Extend `input_content_types` enum list to include `protein to protein interaction score`.
* Extend `input_content_types` enum list to include `tissue positions`.
* Extend `input_content_types` enum list to include `sample sort parameters`.
* Extend `input_content_types` enum list to include `sequence barcodes`.
* Extend `input_content_types` enum list to include `SNP effect matrix`.
* Extend `input_content_types` enum list to include `variants`.
* Extend `input_content_types` enum list to include `variant effects`.
* Extend `input_content_types` enum list to include `variant to element mapping`.
* Extend `output_content_types` enum list to include `peaks`.
* Extend `output_content_types` enum list to include `detected tissue`.
* Extend `output_content_types` enum list to include `low resolution tissue`.
* Extend `output_content_types` enum list to include `high resolution tissue`.
* Extend `output_content_types` enum list to include `fiducial alignment`.
* Extend `output_content_types` enum list to include `edge weights`.
* Extend `output_content_types` enum list to include `graph structure`.
* Extend `output_content_types` enum list to include `position weight matrix`.
* Extend `output_content_types` enum list to include `barcode to element mapping`.
* Extend `output_content_types` enum list to include `barcode to sample mapping`.
* Extend `output_content_types` enum list to include `differential gene expression quantifications`.
* Extend `output_content_types` enum list to include `differential transcript expression quantifications`.
* Extend `output_content_types` enum list to include `editing templates`.
* Extend `output_content_types` enum list to include `element quantifications`.
* Extend `output_content_types` enum list to include `elements reference`.
* Extend `output_content_types` enum list to include `fold change over control`.
* Extend `output_content_types` enum list to include `guide quantifications`.
* Extend `output_content_types` enum list to include `guide RNA sequences`.
* Extend `output_content_types` enum list to include `MPRA sequence designs`.
* Extend `output_content_types` enum list to include `prime editing guide RNA sequences`.
* Extend `output_content_types` enum list to include `protein to protein interaction score`.
* Extend `output_content_types` enum list to include `tissue positions`.
* Extend `output_content_types` enum list to include `sample sort parameters`.
* Extend `output_content_types` enum list to include `sequence barcodes`.
* Extend `output_content_types` enum list to include `SNP effect matrix`.
* Extend `output_content_types` enum list to include `variants`.
* Extend `output_content_types` enum list to include `variant effects`.
* Extend `output_content_types` enum list to include `variant to element mapping`.

### Schema version 5

* Require `release_timestamp` for any objects with `released` or `archived` status.

### Minor changes since schema version 4

* Update `aliases` regex to add `buenrostro-bernstein` as a namespace.
* Add `release_timestamp`.
* Add `archived` to `status`.

### Schema version 4

* Disallow empty strings in `description`.

### Schema version 3

* Require `lab` and `award`.

### Schema version 2

* Require a minimum of 1 item for `analysis_step_types`, `parents`, `input_content_types`, and `output_content_types`.

### Minor changes since schema version 1

* Add `seqspec`, `contact matrix`, `sparse gene count matrix`, `sparse peak count matrix`, `sparse transcript count matrix`, and `transcriptome annotations` to `input_content_types` and `output_content_types`.
