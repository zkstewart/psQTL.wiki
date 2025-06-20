# Things to do before running psQTL
## Format a metadata file
psQTL requires you to format a metadata file as a tab-delimited text file (.TSV) with **two columns** and **no header**. See a mock example below.

```
sample1	group1
sample2	group1
sample3	group2
sample4	group2
```

The left column must contain your sample identifiers, with the right column indicating which *group* the sample belongs to with the possible options being *group1* or *group2*. It doesn't matter which phenotype is labelled as *group1* or *group2* as this will not influence your results. For example, it doesn't matter if your *group1* is disease-resitant and *group2* is disease-susceptible or vice versa. You just need to partition your samples into two populations.

For the sample identifiers, if you are providing BAM files for psQTL to analyse and call variants from, you should ensure that the start of each file begins with that sample identifier and is immediately followed by a consistent file suffix. For a sample termed `sample1`, you should ensure that you have a BAM file that looks like `sample1{bamSuffix}` where `{bamSuffix}` is provided on the command line using the `--bamSuffix` option.

If you've provided a VCF file, then these sample identifiers should be the same as found in your VCF header line that begins with `#CHROM`.

You *can* provide a metadata file that *doesn't exactly match* your VCF or BAM files. If you do so, the VCF filtering will only consider the samples contained within your metadata file, and results produced by `psQTL_proc.py` will only use the indicated samples when calculating the segregation statistics. However, I think you should avoid doing so unless you're intentionally using this mechanism to filter your results. The program will warn you when there's a discrepancy.

# Running psQTL_prep.py
## Directory setup
For any psQTL analysis, you must first *initialise* a working directory like:

`python /location/of/psQTL_prep.py initialise -d /location/to/run/the/analysis`

Using the *initialise* function, or when using the *call* or *depth* functions afterwards, you must indicate a metadata file and one of either:
1. One or more BAM files or directories containing BAM files, in order to facilitate variant calling and/or CNV prediction.
2. A VCF file you've already produced using your own methodology.

BAM files can be produced using any conventionally applied process of mapping reads to a genome, so long as they are sorted appropriately i.e., by coordinates. And any valid VCF file with genotype (GT) values should be acceptable.

## Inputting your own VCF with called variants
If you do not want to leave variant calling to psQTL's automatic system (detailed below), you can produce your own VCF using any variant calling pipeline. If your samples are not diploid, you *must* call variants yourself, as psQTL's automatic system is only designed to handle diploidy.

Specifying your own VCF file can be done like:

`python /location/of/psQTL_prep.py initialise -d /location/to/run/the/analysis --fvcf yourfile.vcf`

**All downstream psQTL processes are compatible with any level of ploidy**, with a notable exception that some segregation statistics are only capable of handling even number ploidy levels (e.g., diploid or tetraploid, but not triploid). You can still use the standard Euclidean distance statistic in these instances.

## Calling small variants
Variant calling is optionally assisted through the `psQTL_prep.py call` function. It automates a process involving *bcftools mpileup* followed by *bcftools call* with variant normalisation steps involving *bcftools norm* and *vt decompose_blocksub*.

The options you'll need to specify to allow this to occur are:
- The ploidy level of your samples with the `-p` argument.
  - Note that ***only diploidy is supported with variant calling***, and any value other than `2` here will be rejected.
- BAM files or directories containing BAM files through `--bam`.
- A BAM suffix through `--bamSuffix`.
  - Directories provided to `--bam` will be checked for files ending with this suffix, and will be included in the analysis.
- A variant quality score to filter on through `--qual`.
  - The recommended value is `30` but you may increase this to make it more strict, or decrease it to reduce the amount of filtration.

Variant calling will produce a raw and filtered VCF file with standard formatting for downstream analysis.

## Predicting CNVs
Copy number variant (CNV) prediction is optionally assisted through the `psQTL_prep.py depth` function. It automates a process involving *samtools depth* from which position depth values are summed within non-overlapping window regions. The median depth value of each chromosome within each sample is determined, and the depth of each window is divided by that value to give the median-normalised depth. See the [About segregation statistics](https://github.com/zkstewart/psQTL/wiki/About-segregation-statistics#median-normalised-coverage-for-cnv-prediction) page for more details.

The options you'll need to specify to allow this to occur are:
- The ploidy level of your samples with the `-p` argument.
  - Unlike with variant calling, ***any level of ploidy is supported when calling CNVs***.
- The `--bam` and `--bamSuffix` arguments; see notes in [Calling small variants](#calling-small-variants) above.
- The window size to sum read alignments within using `--windowSize`.
  - We ideally want to pick a size that isn't *too small* and hence subject to bias from random data variations, but also not *too big* such that real CNVs get hidden by their adjacent non-CNV regions.
  - The recommended size of `1000` should balance these goals when working with WGS.
  - For sequencing which generates data unevenly across the genome (e.g., exome or DArT sequencing) consider increasing this value to `10000` or higher.

The CNV prediction will produce a VCF-*like* file. It does not contain the normal information fields that a true VCF has, but it conforms to VCF styling from the `#CHROM` line onwards albeit with dummy values used for the `REF` and `ALT` fields. 

# Running psQTL_proc.py
The variant calls or CNV predictions are **proc**essed with the `psQTL_proc.py` script. When using this script, you can calculate the Euclidean distance (ED) between population genotypes with `psQTL_proc.py ed`. You can also choose to run Sparse Partial Least Squares Discriminant Analysis (sPLS-DA) with `psQTL_proc.py splsda`. For details about the statistics underlying ED and sPLS-DA analyses, see [the wiki page detailing these statistics](https://github.com/zkstewart/psQTL/wiki/About-segregation-statistics) for details. Such information is important to consider if you intend to alter default parameters, although these defaults should be suitable on most analyses and hence not require your intervention.

Additionally, you can specify whether you want to assess small variants (`-i call`), CNVs (`-i depth`), or both (`-i call depth`). When performing `splsda`, choosing both will perform an additional *results integration* step which considers results predicted from both `call` and `depth`.

Ploidy values do not need to be specified here or in any subsequent parts of psQTL, as this is inferred based on the formatting of the variant call VCF and CNV VCF-*like* files.

## Calculating Euclidean Distance for QTL segregation
The Euclidean distance (ED) between groups for each variant is computed via `psQTL_proc.py ed`. The optional parameter to pay attention to here is:

- Two parent sample IDs can be provided to `--parents` which will allow an additional segregation statistic to be calculated.
  - See the [Important parameters](https://github.com/zkstewart/psQTL/wiki/Important-parameters) page for more details.

The output file is in TSV format, with eight columns denoted by a header row. These columns include:
- CHROM
  - The contig identifier from your genome FASTA file.
- POSI
  - The position (in bp) of your variant OR the starting position of the window that depth values were summarised into.
- variant
  - A simple description of what type of variant is being described: 'snp' or 'indel'
- group1_alleles
  - The number of alleles which were genotyped at this position for the samples belonging to group 1.
- group1_alleles_possible
  - The number of alleles that could have been genotyped in group 1, had all samples been called. Used for filtering results during `psQTL_post.py`
- group2_alleles & group2_alleles_possible
  - As above, but for group 2.
- euclideanDistance
  - The ED segregation statistic calculated at this position.

Note however that this file is not necessarily intended for manual investigation; psQTL is focused on data *visualisation*, and hence this data file is primarily intended for subsequent plotting to explore results.

## Running sPLS-DA for QTL segregation
Running `psQTL_proc.py splsda` will generate results complementary to that seen when predicting Euclidean distance. Notably, it calculates the Balanced Error Rate (BER) in windows, and selects a minimal set of variants which maximise the ability to predict which group each sample belongs to. Several optional parameters exist for this, which include:

- `--threads` to speed up analysis when multiple CPU threads are available.
- `--windowSize` to specify the size of non-overlapping windows to run local sPLS-DA within.
- `--maf` to specify the Minor Allele Frequency for filtering variants
  - Rare variants are unlikely to contribute relevant information for the sPLS-DA algorithm, and significantly slow computation down if present.
- `--ber` to specify the maximum Balanced Error Rate allowed when selecting variants.
  - The default of `0.4` means that sPLS-DA must be able to predict at least `(0.5 - 0.4) * 2 * 100 = 20%` of samples accurately within group1 and group2.
  - In a non-mathsy way, a BER of `0.5` means that the algorithm is incapable of telling what group each sample belongs to any better than random chance, with decreases down towards `0` indicating less errors made when assigning samples to their group.
- `--maxiters` to specify the maximum number of iterations that sPLS-DA should use when trying to converge upon a stable solution.
  - It's important that this value be high for results accuracy, since sPLS-DA is non-deterministic and can give different results each time you run it. A high `--maxiters` will help to offset that.
- `--nrepeat` to indicate the number of times for sPLS-DA to run fold validation when assessing how stable its solution is.
  - Having a higher value here will help you to identify how robust your results are.

Two output files are made in TSV format. The `psQTL_[call/depth].BER.tsv` file has columns including:
- chrom
  - The contig identifier from your genome FASTA file.
- pos
  - The position (in bp) of the start of the window that local sPLS-DA was performed within.
- BER
  - The Balanced Error Rate of sample classification when using the variants or CNVs in this region to predict which group each sample belongs to.

The `psQTL_[call/depth].selected.tsv` file has columns including:
- chrom
  - The contig identifier from your genome FASTA file.
- pos
  - The position (in bp) of your variant OR the starting position of the window that depth values were summarised into.
- stability
  - A ratio from `0` to `1`, equivalent to `0%` to `100%`, indicating how often the variant or CNV is chosen when optimally classifying samples.
  - This can be interpreted similarly to bootstrapping as employed in phylogenetics.
- abs_loading
  - How *important* the variant or CNV is when predicting sample classes. In other words, how influential is this variant when predicting the sample class?
  - This is akin to the loading value when producing a PCA plot.
- direction
  - This refers to the sign of the original loading value before it had its absolute value taken.
  - *Left* refers to a negative sign, and *Right* refers to a positive sign.

Note that none of the `stability`, `abs_loading`, or `direction` values are considered by psQTL. They are provided for manual inspection only, but may be used in subsequent psQTL updates if that would benefit the interpretation of results.

If you run `psQTL_proc.py splsda -i call depth`, an additional step of *results integration* will occur and give rise to the `psQTL_integrative.selected.tsv` file. This has all the same columns as the previously mentioned, but is also includes:

- type
  - Whether the selected variant was from `call` or `depth`.

As with the ED results files, these are not necessarily intended for manual investigation. The results are to be incorporated into plots later.

# Running psQTL_post.py
## Plotting results
**Proc**essed results can be plotted using the `psQTL_post.py` script. You might plot variant calls with `-i call`, CNVs with `-i depth`, or both with `-i call depth`.

Similarly, you can plot ED and/or sPLS-DA results with `-m ed splsda`.

The types of plots to produce (using `-p`) can be configured as being **one or more** of the below options:
- `line` plot
  - The line plot shows ED or BER (adjusted to be Balanced Accuracy instead) values across the genome, which can help to visualise peaks or troughs in segregation statistics.
  - The `--wma` option controls how much smoothing is applied using a Weighted Moving Average of the segregation statistic.
- `scatter` plot
  - Indicating both line and scatter plots (`-p line scatter`) these are combined into a single plot.
  - For ED: scatter plots show the same underlying data as the line plot, but without smoothing.
  - For sPLS-DA: scatter plots show the selected variant locations.
- `coverage` plot
  - The coverage plot helps to reveal how each group's median-normalised read depth varies across the genome. Specifically, it might show where CNVs occur in one group but not the other.
  - The `--coverageSamples` option lets you plot one or more samples as individual lines in the coverage plot. This might help you to see what the parent(s) of your segregating phenotypes look like when it comes to CNVs.
- `genes` plot
  - The genes plot shows the location of gene models within plotted regions. It may help to identify which genes occur in regions where segregation statistics peak or trough.
  - If choosing to make this plot, you must also use the `--annotation` to input a GFF3 file containing annotations to be parsed and presented.

If you specify both `line` and `scatter`, the line will be presented atop the scatter points in the same row/track of the plot. And as mentioned, you can specify multiple plot types to produce a single figure where all are presented with a common X-axis to allow visual identification of regions where different statistics behave similarly.

Importantly, you can raise ED values to a power using `--power`. By default the power value is `4` which helps to minimise noise and amplify signal.

Plotting can be done on all chromosomes, on a selection of one or more specified chromosomes, or in bounded regions within specified chromosomes using the `--regions` option. For example:
- If you omit the `--regions` option, **all** chromosomes will be plotted.
- If you just provide one or more values e.g. `--regions chr1 chr2`, then you will plot only the specified chromosomes.
- You can provide ranges e.g., `--regions chr1:100000-250000 chr1:500000-800000 chr2:2000000-3000000` to only plot within the specified regions of those chromosomes.

Variants can be filtered at this stage to allow for exploration of important trends. Specifically, the proportion of variants which are allowed to be ungenotyped in each group is controlled by `--missing`.
- This value can range from `0` (0% are allowed to be missing; **strict**) to `1` (100% are allowed to be missing; **relaxed**) with the default recommendation being `0.5`.
- If you specify a value of `0.5`, then we will filter out a variant if it's missing (i.e., hasn't been genotyped) in more than 50% of the samples in **either group**. Hence, if a variant has no samples genotyped (100% missing) in group 1, regardless of what we see in group 2, we will omit the variant from results plotting.
- This filtering is *very important* to ensure that segregation results are not arising from comparison of a single sample in (e.g.,) `group 1` when compared to all samples in `group 2`. Hence, you should leave this at `0.5` or even consider making it more strict if you have small group sizes.

## Plot styles
Plots can be produced in horizontal layout with `-s horizontal` or in Circos style using `-s circos`. Data is presented similarly in either style, with the main difference being how gene models are displayed. Specifically, Circos plots will simply show the location of gene models. Horizontal plots instead show the exon-intron structure of genes, and indicate the gene model name.

Because of these behaviours, a suggested approach is to:
1. Using `-s circos` to produce chromosome-wide plots which will allow you to visualise where QTL(s) are likely to reside. You can then,
2. Use `-s horizontal` alongside `--regions` to produce zoomed-in plots of QTL regions.

## Tips for producing good plots
The `coverage` plot type is best visualised in zoomed-in genomic regions, rather than across the whole genome. This is especially true when using a small window size like the default of `1000`.

The same is true for the `genes` plot type, which may only be legible when plotted within zoomed-in regions. At a whole-genome level, gene models are too small to be usefully visualised.

## Reporting gene proximity
This functionality is half-implemented and will come in a future psQTL update.

The goal of gene proximity reporting is to make it easier to locate candidate genes that are in proximity to potential QTLs e.g., SNPs or CNVs or genomic windows where the segregation statistics are elevated.
