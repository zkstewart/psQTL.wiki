# An example plot - same data, different plot type
<img src="https://raw.githubusercontent.com/wiki/zkstewart/psQTL/images/circos_and_horizontal_plot.png" alt="The same dataset visualised by psQTL in Circos and horizontal format" width=900 >

# Plot interpretation
The main results for interrogation from psQTL come in the form of its plots. Each plot can represent a huge amount of data relating to your species' entire genome, or just local regions.

As an overall philosophy, psQTL aims to represent QTLs as *peaks* in segregation statistics. If you have a segregating QTL in your population, you should ***see*** where it is located based on peaks in your Euclidean distance (ED) or Balanced Accuracy (BA), or where sPLS-DA has selected SNPs and/or CNVs.

## Scatter plot
Scatter plots are used to annotate several details on your plots, which includes:
1. The ED of individual 'call' variants or 'depth' CNVs as red dots.
2. The 'call' variants or 'depth' CNVs that were *selected* by sPLS-DA when analysing each dataset ('call' and 'depth') separately; shown as yellow diamonds.
3. The 'call' variants and 'depth' CNVs' that were chosen a second time during sPLS-DA *integration* of the two datasets; shown as green diamonds.

QTLs are expected to appear as having higher ED values than non-QTL regions. With default settings, the highest value attainable is an ED of `4` for perfect segregation of alleles/genotypes between groups.

QTLs are also expected to correspond to locations where SNPs and/or CNVs have been selected or integrated by sPLS-DA.

## Line plot
Line plots are used to annotate details which include:
1. The Weighted Moving Average (WMA) of the Euclidean distance for 'call' variants or 'depth' CNVs as a blue line.
2. The WMA of sPLS-DA's ability to predict which group a sample belongs to (as measured by the BA value), calculated for each genomic region; shown as a purple line.

QTLs are expected to appear as having higher ED and/or BA values than non-QTL regions. The highest value attainable for BA is a value of `1` indicating that sPLS-DA was able to perfectly predict which group each sample belonged to based on their alleles/genotypes.

## Coverage plot
Coverage plots are used to visualise how the median-normalised coverage differs between your two groups. You can also individually plot up to 3 samples to see how their coverage compares to the groups. The median-normalised coverage values are how CNVs are predicted, and hence you can visually corroborate these results and also see whether it's likely that a deletion or duplication exists in one group relative to the other. See the [About segregation statistics](https://github.com/zkstewart/psQTL/wiki/About-segregation-statistics#median-normalised-coverage-for-cnv-prediction) page for more details.

As way of example, see the plot below. The peak in ED statistics corresponds to regions where group 1's coverage value increases relative to what we see for group 2. We could interpret this as there being duplications in group 1, and/or deletions in group 2; regardless, we have more allele copies in group 1 relative to group 2. In the centre, we see a region with a high amount of variability within each group. That variability contributes to the segregation statistic being low, since no clear trend exists.

<img src="https://raw.githubusercontent.com/wiki/zkstewart/psQTL/images/coverage_example_plot.png" alt="A horizontal plot showing the Euclidean distance in the top row, and coverage data in the second, bottom row" width=600 >

Note that coverage plots can quickly become illegible as your plotted region size increases. As such, coverage plots are best performed in combination with the `--regions` option when viewing a *zoomed in* region of the genome.

## Gene plot
Gene plots are used to visually contextualise QTL regions with respect to possible candidate genes which occur in those regions. Genes can be plotted in Circos or horizontal layout, with an example of the same set of genes visualised in both styles shown below.

<img src="https://raw.githubusercontent.com/wiki/zkstewart/psQTL/images/gene_example_plot.png" alt="The same set of genes visualised by psQTL in Circos and horizontal format" width=900 >

Horizontal plots provide a richer visualisation of the gene, including its intron-exon structure and the gene ID. Exons are coloured in blue, and CDS are coloured in orange, with CDS as the top 'layer' in the plot. Hence, when you see blue colour, you're likely looking at UTR since the CDS region isn't overlapping it.

Note that gene plots, just like coverage plots, can quickly become illegible as plotted region size increases.

## Horizontal versus Circos plots
As you've seen in a few examples, horizonal and Circos are plotting the same data, albeit with some differences in how genes are displayed. You should experiment with the type of visualisation that best suits your data.

However, as a point of advice: Circos plots are best for visualising whole-genome scale results, where you should omit the coverage and gene plot data. Your *zoomed in* regions can then be plotted horizontally with the coverage and/or gene data to better interpret any CNV variant(s) and to locate potential candidate genes.

# Report interpretation
psQTL can format report tables to allow for a different way of interrogating your results. Report tables are useful when trying to identify candidate genes with a variety of different approaches being possible.

All ED values are reported after power transformation.

## Gene reports
Gene reports, produced with `psQTL_post.py report -t genes`, provide a gene-centric way of summarising useful statistics. These reports begin with the following columns:

- gene_id
  - The ID of the *gene*, as derived from the input GFF3 provided through the `-a` argument.
  - Note that psQTL chooses to focus on the *longest mRNA sequence* for a gene model, if multiple splice isoforms exist. Hence, the ID of the *gene* is actually the ID of the ***representative mRNA model***.
- contig
  - The ID of the contig that gene is annotated on.
- strand
  - Either `+` or `-` reflecting whether the gene is annotated on the positive or negative strand of the genome.
- gene_start
  - The beginning coordinate of the representative mRNA.
- gene_end
  - The end coordinate of the representative mRNA.

Slightly different tables are produced when assessing Euclidean distance for 'call' (`-m ed-call`) or 'depth' (`-m ed-depth`) results, as well as for sPLS-DA results (`-m splsda`)

### 'ed-call' gene report
In addition to the columns shared by all gene reports, this report contains additional columns, including:

- N1
  - The number of variants which occur in proximity to this gene with an ED >= 1.
  - This statistic can help to locate genes which occur in regions with a large number of segregating variants.
- max_ED_within_radius
  - The maximum ED value of any variant within `--radius` of this gene.
- num_exon / num_intron
  - The number of variants that occur within their respective regions of this gene.
- exon_mean / intron_mean
  - The mean ED of variants that occur within their respective regions of this gene.
- num_adjacent
  - The number of variants that occur within `--radius` of this gene (but are not overlapping the gene itself).
- adjacent_mean
  - The mean ED of variants that occur within `--radius` of this gene (but are not overlapping the gene itself).

### 'ed-depth' gene report
In addition to the columns shared by all gene reports, this report contains additional columns, including:

- N1
  - The number of CNVs which occur in proximity to this gene with an ED >= 1.
- max_ED_within_radius
  - The maximum ED value of any CNV within `--radius` of this gene.
- num_overlapping
  - The number of CNVs that overlap any length of this gene model (intron or exon).
- overlapping_mean
  - The mean ED of CNVs that overlap any length of this gene model (intron or exon).
- num_adjacent
  - The number of CNVs that occur within `--radius` of this gene (but are not overlapping the gene itself).
- adjacent_mean
  - The mean ED of CNVs that occur within `--radius` of this gene (but are not overlapping the gene itself).

### 'splsda' gene report
In addition to the columns shared by all gene reports, this report contains additional columns, including:

- num_adjacent_call_selected / num_adjacent_depth_selected
  - The number of 'call' variants and/or 'depth' CNVs that were *selected* by sPLS-DA, and are found within `--radius` of this gene (but are not overlapping the gene itself).
- num_overlapping_call_selected / num_overlapping_depth_selected
  - The number of 'call' variants and/or 'depth' CNVs that were *selected* by sPLS-DA, and are overlapping any portion of the gene (intron or exon).
- num_adjacent_integrated_selected
  - The number of 'call' variants and/or 'depth' CNVs that were *integrated* by sPLS-DA, and are found within `--radius` of this gene (but are not overlapping the gene itself).
- num_overlapping_integrated_selected
  - The number of 'call' variants and/or 'depth' CNVs that were *integrated* by sPLS-DA, and are overlapping any portion of the gene (intron or exon).

## Marker reports
Marker reports, produced with `psQTL_post.py report -t markers`, instead focus on providing statistics associated with specific markers i.e., 'call' variants or 'depth' CNVs or any type of variant selected by sPLS-DA. These reports are made up of four columns, which include:

- contig
  - The ID of the contig the marker is located within.
- position
  - The position of the marker along the contig (in bp).
- statistic
  - If run with `-m ed-call` or `-m ed-depth`, this will be equal to the ED at this position.
  - If run with `-m splsda`, this will indicate whether the feature was selected from the `call` dataset or the `depth` dataset, or if it was chosen as an `integrated` feature.
- nearest_gene
  - The ID of the gene this marker either 1) occurs within, or is 2) most proximally within `--radius` distance of.
  - If ties occur, both gene IDs are listed with '; ' separation.

# sPLS-DA results interpretation
First, see the [About segregation statistics](https://github.com/zkstewart/psQTL/wiki/About-segregation-statistics#sPLS-DA-for-QTL-segregation) page for an initial primer on the statistics underlying sPLS-DA analysis.

## Balanced Accuracy
For practical purposes, think of the Balanced Accuracy (BA) as referring to the ability for sPLS-DA to predict the group labels (`group1` or `group2`) of your samples, as a value from 0 (0% prediction success; complete inability to discern groups) to 1 (100% prediction success; it got every sample predicted perfectly).

This statistic is calculated within local regions of the genome without making use of *sparse feature selection*, which means that every single SNP or CNV within the window is used as part of the prediction process. This statistic is thus useful for finding regions in your genome where QTLs may occur, and to guide your investigation of candidates genes within these regions.

## Selected features
The features selected by sPLS-DA occur at the end of the windowed analysis, where we employ *sparse feature selection* to pick out SNPs and/or CNVs that, practically, may be useful markers for genomic selection but **do not necessarily indicate that one candidate region is "more important" than another**.

The reason is that *sparse feature selection* will avoid choosing "redundant" features. For example, consider a scenario where two QTLs occur in a genome, and the SNPs that occur there perfectly segregate between groups; `group1` has a homozygous reference `0/0` and `group2` has a homozygous variant `1/1`. In this scenario, both regions are obvious QTLs which likely influence the phenotype. However, these features are "redundant" when it comes to predicting whether a sample belongs to `group1` or `group2`. As such, the sPLS-DA process will only *choose* or *select* one of these.

Because of this, it is important to keep in mind what the feature selection is trying to accomplish. The method doesn't guarantee that each and every QTL will have a feature selected in or nearby the QTL. Thus, selected features should only be expected to 1) identify the largest effect major QTL, and 2) choose a marker that is linked to that QTL.

## Integrative predictions
The integrative sPLS-DA step will produce one additional file which is not plotted or reported on elsewhere, and is solely for manual inspection. This is the `psQTL_integrative.predictions.tsv` file, which you can find within the `splsda` subfolder of your working directory.

This file is formatted with the following columns:
- samples
  - This column does not have a header; it lists the sample identifiers.
- group1 / group2
  - Shows the predicted *dummy variables* that sPLS-DA uses. In simple terms, larger positive values here reflect greater confidence in the sPLS-DA prediction that it belongs to one group or the other.
- predicted_group
  - Indicates whether the `group1` or `group2` column had the greater positive value, hence giving sPLS-DA's prediction of the sample's group.
- true_group
  - Indicates the actual group that your sample belongs to, according to the metadata file you input when running psQTL.

This file may be useful for interrogating your phenotyping efforts. For example, if you notice some of your samples being misclassified by sPLS-DA, that could reflect a failing of sPLS-DA to correctly classify your sample ***or*** it could reflect potential error in your phenotyping. This should only be relevant for you to inspect if your phenotype is difficult to measure accurately and you suspect you may have issues with this.
