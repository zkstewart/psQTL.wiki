# psQTL_prep.py
## --windowSize
The `--windowSize` parameter of `psQTL_prep.py` is used specifically when calling CNVs, and has no influence on small variant handling. During CNV calling, read alignments are summed within non-overlapping windows along each chromosome/contig; `--windowSize` controls the size of this window.

There are several reasons for doing this, rather than looking at each individual nucleotide position. These include:
1. Read alignment depth per position can vary quite a lot over short spans, so summing read depth in larger windows allows for some of that variability to be smoothed out.
2. It reduces the computation time for read depth, since treating each individual position in the genome as a separate data point would massively increase the computation time.
3. CNVs are generally defined as being insertions or deletions of 1,000 bp or longer, and the default value for psQTL reflects that desire for true CNVs to be located rather than shorter indels which may already be detected during variant calling.

The default of `1000` is recommended for WGS data, but if you are using a form of sequencing which does not evenly cover all genomic regions e.g., exome or DArT sequencing, you may want to **increase** this value. In short, your goal would be to choose a value that:
- Is large enough to allow for multiple sequenced regions to be summed together to minimise data variability effects.
  - For exome sequencing this might be based on the average length of a gene (introns included).
  - For DArT sequencing this might be based on the average expected spacing between each restriction enzyme site.
- Is narrow enough to allow real CNVs to be identified without having their variation 'smoothed' over by summing them with adjacent non-CNV regions.

Choosing a window size that potentially encompasses two of those features (i.e., the average length of a gene, or the spacing between enzyme sites) may be a useful objective metric to base your decision around.

Otherwise, I would recommend you try running psQTL with a step-wise increase in the window size from `10000` to `100000` to see how that impacts your CNV segregation results.

## -p
The `-p` parameter of `psQTL_prep.py` is used specifically when calling CNVs. The only influence it has on small variant handling is to raise an error if you try to call variants in a non-diploid, to make it clear that this behaviour isn't supported by psQTL's inbuilt variant calling pipeline.

Internally, knowing the ploidy level lets psQTL better assess the median-normalised coverage of read alignments to determine how many allele copies are likely to be present. This of course gives better identification of CNV occurrence between phenotype groups.

# psQTL_proc.py
## --parents
The `--parents` parameter of `psQTL_proc.py` is used when **both parents** are known for your segregating groups. It is **completely optional**, and is used to calculate some additional segregation statistics that benefit from knowledge of parental genotypes (see [About segregation statistics](https://github.com/zkstewart/psQTL/wiki/About-segregation-statistics) for more details). If a sufficient number of samples get filtered by this step, the `--missing` filter (detailed below) may result in the entire variant being filtered out.

One additional benefit is that psQTL will filter genotype calls in progeny that are impossible given the known parental genotypes. For example, if the two parent genotypes are `0/0` and `1/1`, all progeny are expected to have a genotype of `0/1`; any deviation from this is not possible and will result in the sample(s) being filtered.

Note that the `--parents` parameter is **incompatible with odd-numbered ploidy values** since it is difficult or impossible to identify which allele is being inherited from a parent when aneuploid gametes are involved.

## --considerIdentical
This is **not an important parameter for you to modify** but is detailed here to address any questions or concerns. In short, psQTL will default to ignoring situations where both progeny groups have a single, identical genotype being shared.

Most standard VCFs will only list variant sites, and so *invariant* sites like all samples having the reference allele are omitted by default. However, it can be the case that *all samples have the alternate allele*, and these *will* be included in a VCF output. If there is no segregation in the genotype within the two groups, we are uninterested in the position for the same reason we do not need to consider *invariant* reference alleles.

By specifying `--considerIdentical`, you are explicitly telling psQTL to not do this. I am currently unaware of a situation where you would want to consider *invariant* sites, but the option is provided here just in case!

## --splsdaWindowSize
The `--splsdaWindowSize` of `psQTL_proc.py` is different than the `--windowSize` as seen in `psQTL_prep.py`.

`splsdaWindowSize` is used specifically when using sPLS-DA to identify ***genomic regions*** which segregate between groups, as opposed to individually segregating SNPs or CNVs.

The default value of `100000` is intended to group multiple SNPs or multiple CNVs together for combined analysis. As such, this value should be equal to or larger than the `--windowSize` used when predicting CNVs.

## --maf
The `--maf` parameter of `psQTL_proc.py` is used only during sPLS-DA analysis, and specifies the **Minor Allele Frequency** (MAF) value. It is used to speed up the analysis which may otherwise be *incredibly slow* if we do not filter variants or CNVs with a low MAF. Variants or CNVs with a low MAF are unlikely to be truly segregating across groups, and their filtration does not result in any relevant data points being omitted.

## --ber
The `--ber` parameter of `psQTL_proc.py` is used only during sPLS-DA analysis, and specifies the **Balanced Error Rate** (BER) value. It is also used to speed up the analysis by only identifying SNPs or CNVs within regions that offer some benefit for predicting which group each sample belongs to. A value of `0.5` means that sPLS-DA is completely unable to predict a sample's group based on the variants that occur within the region, with values approaching `0` indicating greater success with this prediction.

## --maxiters and --nrepeat
The `--maxiters` and `--nrepeat` parameters of `psQTL_proc.py` are only used during sPLS-DA analysis. They are used during cross-fold validation of group prediction results, and having higher values here will generally gives your results more robustness. This is a tradeoff against time, as increasing either value will have a major impact on the time to complete the sPLS-DA analysis.

It is recommended that you leave these at default, and only consider reducing them if you lack the computational resources or time to run it otherwise.

# psQTL_post.py
## -m
The `-m` parameter of `psQTL_post.py` controls what type of measurements we want to visualise or report, specifically referring to ED measurements or sPLS-DA values including BA and selected 'call' or 'depth' variants.

When plotting, you can specify one or both of `ed` and `splsda`. Specifying both means you will visualise both measurement types as separate rows or tracks in the output plots.

When reporting, you instead specify one of either `ed-call`, `ed-depth`, or `splsda`. Only one value can be reported on in each file, so we need to combine what is the `-i` and `-m` parameters that you find in the plotting module.

## --ed
The `--ed` parameter of `psQTL_post.py` controls which ED result you want to visualise or report on. You can choose to assess the results from the standard `alleles` ED formula, the alternative `genotypes` ED formula, or, if you've run with `--parents` during `psQTL_proc.py` you can instead choose the `inheritance` ED results.

## --power
The `--power` parameter of `psQTL_post.py` is used apply a power transformation to all Euclidean distance values. The default value of `4` is appropriate for minimising noise and maximising segregation signals in the data, and is based on the paper cited in the [About segregation statistics](https://github.com/zkstewart/psQTL/wiki/About-segregation-statistics) page. You probably shouldn't change this.

## --regions
The `--regions` parameter of `psQTL_post.py` is used to indicate specific genomic regions you wish to visualise; not specifying any values here will result in the entire genome being visualised. Genomic regions can be specified in `chromosome:start-end` format, with the `chromosome` value expected to refer to contigs identified within the genome FASTA file as input with the `-f` parameter.

Multiple regions from one or more chromosomes can be specified here. This is useful to *zoom in* on peaks in the segregation statistic that may be apparent in an initial entire genome plot.

## --missing
The `--missing` parameter of `psQTL_post.py` is used to filter variants and CNVs for which data is missing in the specified proportion of one or more group. This filtering is *very important* to ensure that segregation results are not arising from comparison of a single sample in (e.g.,) `group 1` when compared to all samples in `group 2`. Hence, you should leave this at `0.5` or even consider making it more strict if you have small group sizes.

## -p and -s
The `-p` parameter of `psQTL_post.py` is used to indicate which plot types you want to produce, with one, some, or all values being able to be specified for a single plot. The `-s` parameter chooses whether you want to produce a Circos or horizontal plot.

Refer to the [Using psQTL](https://github.com/zkstewart/psQTL/wiki/Using-psQTL#plotting-results) page for more details.

## -s
The `-s` parameter of `psQTL_post.py` controls whether the generated plot will be in Circos or horizontal styling. The same data is represented in either plot type, and hence you can choose the most effective form of presentation for your dataset.

## --wma
The `--wma` parameter of `psQTL_post.py` is used to control the **Weighted Moving Average** value for smoothing the line plot. *Decreasing* this value towards `0` will decrease the amount of smoothing, while *increasing* the value will give the line more smoothing.

Line smoothing can be useful both for visual clarity in the plot, as well as to identify genomic regions where the segregation statistic is consistently high or low. This helps to minimise the impact of data variability and potential clarify where QTL regions are occurring.

## --coverageSamples
The `--coverageSamples` parameter of `psQTL_post.py` is used only when you are producing a `coverage` plot with the `-p` parameter. Up to three samples can have their median-normalised read coverage visualised as individual lines in this plot. The remaining members of each group will have their coverage values visualised as a kind of "moving boxplot" with a median line and Q1 and Q3 margins indicated with shading.

Note that the samples input to `--coverageSamples` are **not otherwise included in their group coverage values**. This can let you identify how particular samples might deviate from the rest of their group. However, it is primarily intended for plotting the two parents which may let you identify where each group may be inheriting their CNV(s) from.

## --space
The `--space` parameter of `psQTL_post.py` is used when producing a Circos plot, and controls how much space (in degrees) is left for Y-axis labels. You might increase this from the default of `10` if you find that your Y-axis labels are overlapping the data portion of your plot.

## --radius
The `--radius` parameter of `psQTL_post.py report` is used only for report tabulation. It controls how much of a radius surrounds each gene when it comes to summing the segregation statistics that are proximal to that gene.

An appropriate `--radius` value should make it easier to identify candidate genes which occur nearby variants or CNVs which may influence their function or expression, with the default being `50000` for a distance of 50 Kbp.

## -t
The `-t` parameter of `psQTL_post.py report` is used only for report tabulation. It modifies the output format to summarise statistics with respect to `genes` or `markers` which include 'call' and 'depth' variants.

See the [Interpreting results](https://github.com/zkstewart/psQTL/wiki/Interpreting-results) page for details on these report formats.
