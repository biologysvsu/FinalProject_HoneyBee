## Aggression-associated gene expression in African and European honey bees
Intro: We are using publicly available RNA sequencing data to compare the expression of selected aggression-associated genes in African and European honey bee samples. We first download the sequencing reads, then use STAR to map them to a common honey bee reference genome. Then subread will perform gene expression quantification. Last, we use R to visualize the data in a bar graph. 
### Download the RNA-seq files
1. Request computing resources.
```bash
interact -t 4:00:00 --ntasks-per-node=48
```
2. Go to the shared folder. Then create a new folder and go into it. 
```bash
cd /ocean/projects/bio260081p/shared
mkdir -p bee_transcriptome
cd bee_transcriptome
```
3. Make a list of the sequencing runs. Each SRR accession identifies one sequencing run in NCBI’s Sequence Read Archive (SRA).
```bash
vi srr_accessions.txt
```
4. Press i to enter insert mode, then paste the accessions on separate lines.
```bash
cat << 'EOF' > srr_accessions.txt
SRR10030210
SRR12918257
SRR31156059
SRR989674
EOF
```
5. Press Esc, type :wq, and press Enter to save and exit.
6. Display the file to confirm all four accessions are present.
```bash
cat srr_accessions.txt
```
7. Set up SRA Toolkit. This creates and activates a Conda environment with the tools we need to download the sequencing runs and convert them to FASTQ files.
```bash
module load anaconda3
conda create -n sra-tools -c conda-forge -c bioconda sra-tools -y
conda activate sra-tools
``` 
8. Write the download script. For each accession, prefetch retrieves the sequencing run, and fasterq-dump converts it into FASTQ files in sra-data/. FASTQ files store each read’s sequence and base quality scores. For paired-end runs, --split-files saves the two mates in separate files.
```bash
vi download_sra.sh
```
9. Press i, then paste the script.
```bash
cat << 'EOF' > download_sra.sh
#!/bin/bash
set -euo pipefail

mkdir -p sra-data

while read -r SRR; do
    [ -z "$SRR" ] && continue
    prefetch "$SRR" -O "$PWD/sra-cache"
    fasterq-dump "$SRR" -e 8 --split-files -O sra-data/
done < srr_accessions.txt
EOF
```
10. Press Esc, type :wq then press Enter. 
11. Run the script from the project folder with the sra-tools environment active. The & starts it in the background of the current shell. Start it after you’re in the cluster session you’ll use for the download. Note: error > exit HPC > run using
```bash
chmod +x download_sra.sh
./download_sra.sh
```
### Download the reference genome (fasta) and gene annotation (GTF)
1. Download the reference genome FASTA. This file contains the honey bee genome sequence. Using the same reference for both groups gives STAR a common sequence to map all four runs against. Decompress the downloaded file and name it reference.fasta
```bash
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/003/254/395/GCF_003254395.2_Amel_HAv3.1/GCF_003254395.2_Amel_HAv3.1_genomic.fna.gz
gunzip GCF_003254395.2_Amel_HAv3.1_genomic.fna.gz
mv GCF_003254395.2_Amel_HAv3.1_genomic.fna reference.fasta
```
2. Download the gene annotation GTF. The GTF tells us where genes and exons are located in the reference genome. Use an annotation from the same genome assembly as the FASTA so the coordinates match. Decompress the file and name it annotation.gtf 
```bash
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/003/254/395/GCF_003254395.2_Amel_HAv3.1/GCF_003254395.2_Amel_HAv3.1_genomic.gtf.gz
gunzip GCF_003254395.2_Amel_HAv3.1_genomic.gtf.gz
mv GCF_003254395.2_Amel_HAv3.1_genomic.gtf annotation.gtf
```
### Build the STAR genome index (3hr 16cpus RAM 50GB)
1. Request another interactive session if the first one ended.
```bash
interact -t 4:00:00 --ntasks-per-node=48
```
2. Load STAR and create the index folder.
```bash
module load STAR
mkdir -p star_index
```
3. Generate the genome index. STAR turns the reference sequence into a searchable index so it can quickly find where reads map. It also uses the GTF to identify known splice junctions, which helps it align reads that span two exons.
```bash
STAR --runMode genomeGenerate \
     --runThreadN 16 \
     --genomeDir star_index \
     --genomeFastaFiles reference.fasta \
     --sjdbGTFfile annotation.gtf \
     --sjdbOverhang 100
```
4. Make sure star_index is there and not empty.
```bash
ls -lh star_index
```
5. After this step, the project folder should contain reference.fasta, annotation.gtf, and star_index/. The outline lists 16 CPUs and 50 GB RAM for indexing, while this command uses 48 threads. Confirm the actual allocation before running it and set --runThreadN to a value within the CPUs available.
### Align reads using STAR
STAR maps each RNA-seq run to the same indexed reference genome. Each command gives its outputs a run-specific prefix and requests a BAM file sorted by genomic position. This BAM records where the reads aligned and will be used for gene counting. Check the FASTQ inputs before running STAR. The commands below pass only the _1.fastq file for each run. If a run is paired-end, pass both its _1.fastq and _2.fastq files after --readFilesIn so STAR can align the mates together. If a run is single-end, use the actual filename produced by fasterq-dump.
1. European honey bee
- Create a folder for the European honey bee alignments. Run this from bee_transcriptome.
```bash
mkdir eurobee
cd eurobee
```
- Align the first European run. 
```bash
STAR --genomeDir ../star_index \
     --readFilesIn ../sra-data/SRR10030210_1.fastq \
     --outFileNamePrefix eurobee_rep1_ \
     --runThreadN 32 \
     --outSAMtype BAM SortedByCoordinate
```
- Align the second European run.
```bash
STAR --genomeDir ../star_index \
     --readFilesIn ../sra-data/SRR12918257_1.fastq \
     --outFileNamePrefix eurobee_rep2_ \
     --runThreadN 32 \
     --outSAMtype BAM SortedByCoordinate
```
2. African honey bee
- Return to the project folder
```bash
cd ..
```
- Create a folder for the African honey bee alignments.
```bash
mkdir afribee
cd afribee
```
- Align the first African run.
```bash
STAR --genomeDir ../star_index \
     --readFilesIn ../sra-data/SRR31156059_1.fastq \
     --outFileNamePrefix afribee_rep1_ \
     --runThreadN 32 \
     --outSAMtype BAM SortedByCoordinate
```
- Align the second African run.
```bash
STAR --genomeDir ../star_index \
     --readFilesIn ../sra-data/SRR989674_1.fastq \
     --outFileNamePrefix afribee_rep2_ \
     --runThreadN 32 \
     --outSAMtype BAM SortedByCoordinate
```
3. Check the alignment outputs. Each run should produce a sorted BAM ending in Aligned.sortedByCoord.out.bam and an alignment summary ending in Log.final.out. The summary reports how many reads STAR processed and what fraction mapped to the reference. The sorted BAM is the input for the next stage.
### Quantify gene expression 
1. Set up the software for gene counting and quality checks. This block creates the bioinfo-env Conda environment and installs the analysis tools. FastQC summarizes read quality, STAR performs alignment, and SAMtools helps inspect and manage BAM files. Subread provides featureCounts, which uses the GTF to assign aligned reads to genes.
```bash
module load anaconda3/2024.10-1
conda create --name bioinfo-env python=3.9 -y
conda activate bioinfo-env 
conda install -c bioconda star subread fastqc samtools -y
conda deactivate
```
### Quantify gene expression 
1. Install subread
```bash
module load anaconda3
conda create -n bioinfo -c bioconda subread
conda activate bioinfo
```
2. Go back into correct directory
```bash
cd ..
```
4. Run featureCounts (?)
```bash
featureCounts -T 8 -a annotation.gtf -o counts.txt \
eurobee/eurobee_rep1_Aligned.sortedByCoord.out.bam \
eurobee/eurobee_rep2_Aligned.sortedByCoord.out.bam \
afribee/afribee_rep1_Aligned.sortedByCoord.out.bam \
afribee/afribee_rep2_Aligned.sortedByCoord.out.bam \
```
5. Check the gene counts for the samples.
```bash
cat counts.txt.summary
```
Note: we use featureCounts to assign reads from the four sorted BAM files to genes using annotation.gtf. The output gives us a table of raw counts for each gene in each sample. These counts can then be normalized to account for differences in sequencing depth before we compare the selected aggression-associated genes between the two groups.
### Analyzation and data visualization in R studio
1. Activate the R environment
```bash
conda activate rnaseq
```
2. Open R
```bash
R
```
Note: prompt should change from the [bridges2@-logintutorial4]$ to >
3. From here, there are a few different R scripts to try. 
```bash
### ORIGINAL STUDENT-LED TUTORIAL 3 ###

library(DESeq2)
library(ggplot2)
library(ggrepel)

# 1. Load featureCounts data
counts <- read.table("counts.txt", header=TRUE,
                     row.names=1, sep="\t")
counts <- as.matrix(counts[, -(1:5)])

# 2. Define experimental groups
stopifnot(ncol(counts) == 8)

coldata <- data.frame(
  condition = factor(c(rep("eurobee", 2), rep("afribee", 2)),
                     levels=c("eurobee", "afribee")),
  row.names = colnames(counts)
)

# 3. Run DESeq2 analysis
dds <- DESeqDataSetFromMatrix(
  countData=counts,
  colData=coldata,
  design=~condition
)

dds <- DESeq(dds)
res <- results(dds, contrast=c("condition", "afribee", "eurobee"))

# 4. Save results
write.csv(as.data.frame(res), "DESeq2_results.csv")

# 5. Identify differentially expressed genes
res <- as.data.frame(res)
res$Gene <- rownames(res)
res <- res[!is.na(res$padj) & !is.na(res$log2FoldChange), ]

res$significance <- "Not Significant"
res$significance[res$padj < 0.05 & res$log2FoldChange > 1] <- "Upregulated"
res$significance[res$padj < 0.05 & res$log2FoldChange < -1] <- "Downregulated"

# Count genes in each category
print(table(res$significance))

# 6. Select top 5 upregulated genes
up_genes <- subset(res, significance == "Upregulated")
up_genes <- head(up_genes[order(up_genes$padj), ], 5)

# 7. Select top 5 downregulated genes
down_genes <- subset(res, significance == "Downregulated")
down_genes <- head(down_genes[order(down_genes$padj), ], 5)

# Print selected genes
print(up_genes)
print(down_genes)

# Combine genes for labeling
label_genes <- rbind(up_genes, down_genes)

# 8. Create volcano plot with gene labels
p <- ggplot(res, aes(x=log2FoldChange, y=-log10(padj),
                     color=significance)) +
  geom_point(alpha=0.6, size=1) +
  geom_text_repel(data=label_genes,
                  aes(label=Gene),
                  size=3, max.overlaps=Inf) +
  scale_color_manual(values=c(
    "Not Significant"="gray",
    "Upregulated"="red",
    "Downregulated"="blue")) +
  theme_minimal() +
  labs(title="Differential Gene Expression",
       x="Log2 Fold Change (Afribee vs Eurobee)",
       y="-Log10 Adjusted P-value") +
  theme(legend.position="top")

# 9. Save volcano plot
ggsave("volcano_plot.png", plot=p,
       width=8, height=6, dpi=300)

# 10. Save selected genes
write.csv(label_genes, "top_genes.csv",
          row.names=FALSE)
```
Alternatively, here is an different script. Gene IDs not available to us would need to be replaced for the script to work properly. 
```bash
library(DESeq2)
library(ggplot2)
library(ggrepel)

# 1. Load featureCounts output and remove annotation metadata columns (1:5)
raw_df <- read.table("counts.txt", header = TRUE, row.names = 1,
                     sep = "\t", check.names = FALSE)
counts <- as.matrix(raw_df[, -(1:5)])
stopifnot(ncol(counts) == 4)

# 2. Define experimental conditions (2 European, 2 African)
coldata <- data.frame(
  condition = factor(c("eurobee", "eurobee", "afribee", "afribee"),
                     levels = c("eurobee", "afribee")),
  row.names = colnames(counts)
)

# 3. Run DESeq2 on raw integer counts
dds <- DESeqDataSetFromMatrix(
  countData = counts,
  colData = coldata,
  design = ~condition
)
dds <- DESeq(dds)
res <- results(dds, contrast = c("condition", "afribee", "eurobee"))

# Save full differential expression table
res_df <- as.data.frame(res)
res_df$Gene <- rownames(res_df)
write.csv(res_df, "DESeq2_results.csv", row.names = FALSE)

# 4. Classify DEGs for volcano plot
res_clean <- res_df[!is.na(res_df$padj) & !is.na(res_df$log2FoldChange), ]
res_clean$significance <- "Not Significant"
res_clean$significance[res_clean$padj < 0.05 & res_clean$log2FoldChange > 1] <- "Upregulated"
res_clean$significance[res_clean$padj < 0.05 & res_clean$log2FoldChange < -1] <- "Downregulated"

print(table(res_clean$significance))

up_genes <- head(res_clean[res_clean$significance == "Upregulated", ][
  order(res_clean[res_clean$significance == "Upregulated", "padj"]), ], 5)
down_genes <- head(res_clean[res_clean$significance == "Downregulated", ][
  order(res_clean[res_clean$significance == "Downregulated", "padj"]), ], 5)
label_genes <- rbind(up_genes, down_genes)

p_volcano <- ggplot(res_clean, aes(x = log2FoldChange, y = -log10(padj),
                                  color = significance)) +
  geom_point(alpha = 0.6, size = 1.5) +
  geom_text_repel(data = label_genes, aes(label = Gene),
                  size = 3, max.overlaps = Inf) +
  scale_color_manual(values = c(
    "Not Significant" = "gray",
    "Upregulated" = "red",
    "Downregulated" = "blue"
  )) +
  theme_minimal() +
  labs(title = "Differential Gene Expression (Afribee vs Eurobee)",
       x = "Log2 Fold Change (Afribee vs Eurobee)",
       y = "-Log10 Adjusted P-value") +
  theme(legend.position = "top")

ggsave("volcano_plot.png", plot = p_volcano, width = 8, height = 6, dpi = 300)
write.csv(label_genes, "top_genes.csv", row.names = FALSE)

# 5. Map target aggression genes to IDs present in rownames(dds)
# Replace <...> placeholders with exact gene IDs found in rownames(dds) / annotation.gtf
target_map <- data.frame(
  Target = c("dpr4_ortholog", "drat", "GB53860", "inos", "cyp6g1_2_ortholog"),
  FeatureID = c("LOC724823", "<DRAT_LOC_ID>", "GB53860", "<INOS_LOC_ID>", "<CYP6G1_2_LOC_ID>"),
  stringsAsFactors = FALSE
)

matched_map <- target_map[target_map$FeatureID %in% rownames(dds), ]
print(matched_map)
stopifnot(nrow(matched_map) > 0)

# 6. Extract DESeq2 normalized counts and build bar graph (Mean +/- SE)
norm_counts <- counts(dds, normalized = TRUE)[matched_map$FeatureID, , drop = FALSE]

plot_list <- lapply(seq_len(nrow(matched_map)), function(i) {
  feat_id <- matched_map$FeatureID[i]
  label_name <- paste0(matched_map$Target[i], " (", feat_id, ")")
  vals <- as.numeric(norm_counts[feat_id, ])
  conds <- as.character(coldata$condition)
  agg <- aggregate(vals ~ conds, FUN = function(x) {
    c(mean = mean(x), se = if (length(x) > 1) sd(x) / sqrt(length(x)) else 0)
  })
  data.frame(
    GeneLabel = label_name,
    condition = factor(agg$conds, levels = c("eurobee", "afribee")),
    mean_expr = agg$vals[, "mean"],
    se_expr = agg$vals[, "se"],
    stringsAsFactors = FALSE
  )
})

plot_df <- do.call(rbind, plot_list)

p_bar <- ggplot(plot_df, aes(x = GeneLabel, y = mean_expr, fill = condition)) +
  geom_col(position = position_dodge(width = 0.8), width = 0.7) +
  geom_errorbar(aes(ymin = pmax(0, mean_expr - se_expr),
                    ymax = mean_expr + se_expr),
                position = position_dodge(width = 0.8), width = 0.25) +
  theme_minimal() +
  labs(title = "Aggression-Associated Gene Expression in Honey Bees",
       x = "Target Gene",
       y = "DESeq2 Normalized Counts (Mean +/- SE)",
       fill = "Group") +
  theme(axis.text.x = element_text(angle = 20, hjust = 1))

ggsave("aggression_genes_barplot.png", plot = p_bar, width = 9, height = 6, dpi = 300)
```
