# Euclidean Distance for QTL segregation
Euclidean distance (ED) is a measure of variant segregation that appears to outperform similar metrics including delta SNP or Gprime \[1\]. It has been incorporated into psQTL, with a few variants on the default formula to investigate data in slightly different ways.

All the formulas are designed to be agnostic to whether genotypes are in a biallelic or multiallelic state. Two of the three segregation statistics are agnostic to parent sample genotyping as well as ploidy levels. psQTL is hence capable of working with datasets flexibly and considering variants that other software may filter out.

When interpreting ED values, note that:
- The maximum value that ED can obtain is approximately `1.414213562` prior to any power transformations. When applying the default program behaviour of `--power 4` when plotting, this value can be a maximum of `4`.

If you want to experiment with how any of these ED formulas operate, see the Excel file in the `tests` folder of this repository.

## Allele frequency ED
The default formula for calculating ED has been mathematically formulated as:

<img src="https://raw.githubusercontent.com/wiki/zkstewart/psQTL/images/alleles_ed_formula.png" alt="Allele frequency Euclidean Distance summation formula" width=600 >

The input data are the ***allele frequencies*** as determined from each sample's genotype calling. The resulting value provides an indication of how much the allele frequencies differ between the two groups at each variant or CNV, with large ED values indicating more segregation and values of `0` indicating an identical allele frequency between the two groups.

## Genotype frequency ED
A modified formula for calculating ED has been mathematically formulated as:

<img src="https://raw.githubusercontent.com/wiki/zkstewart/psQTL/images/genotypes_ed_formula.png" alt="Genotype frequency Euclidean Distance summation formula" width=600 >

Unlike the default ED formula, we do not break apart genotype calls into their constituent alleles; we instead simply compare the ***genotype frequencies*** between the two groups.

## Inheritance frequency ED
Another formula for calculating ED has been mathematically formulated as:

<img src="https://raw.githubusercontent.com/wiki/zkstewart/psQTL/images/inheritance_ed_formula.png" alt="Haplotype inheritance Euclidean Distance summation formula" width=900 >

It makes use of an algorithm which blends some of the benefits of the allele frequency and genotype frequency ED methods. It is the only method which requires parent genotypes to be specified, and it also assumes that parents and progeny all have an even ploidy number, since aneuploid inheritance is difficult or impossible to solve.

This method seeks to assign each allele from each sample to the most likely parental haplotype that it was inherited from. In instances where this cannot be conclusively found, alleles can be partially assigned to multiple parental haplotypes.

After obtaining a number for how many alleles are (partially or completely) assigned to each parent's haplotype, the ED formula depicted allows for a comparison of the number of alleles assigned to each parental haplotype between the two groups. This measures the ***haplotype inheritance frequency*** of different parental alleles between the two groups.

Importantly, in instances where it is not possible to assign alleles with greater likelihood to one parent's haplotype than anothers, the result becomes equivalent to the original allele frequency ED.

The benefits of this approach have not yet been quantified. In practice, it has been seen to be less sensitive to noisy genotype calls which can significantly (and negatively) affect the genotype frequency ED, while still using part of the information which the genotype frequency ED benefits from.

# sPLS-DA for QTL segregation
`psQTL_proc.py splsda` will run "local PLS-DA" within non-overlapping windows on each chromosome. The idea for this is akin to "local PCA" whose utility has been previously demonstrated \[2\] when assessing population structure within localised regions of a genome.

This analysis involves unsupervised prediction of which group each sample belongs to, using only the variants or CNVs occurring within each window. This produces a Balanced Error Rate (BER) within each window, which ranges from `0.5` (i.e., prediction result is no better than random chance) to `0` (i.e., prediction result is perfectly correct). psQTL performs simple internal filtering to select *features* (i.e., SNPs, indels, or CNVs) from within each window based on how much information they contribute to the classification outcome.

After going through each window, we then run a final sPLS-DA across the whole genome using only features that passed filtration from each window. This algorithm will select the minimal number of features which maximally contribute to classification outcome of sample groupings. Each feature selected will, in theory, contribute a *different kind of information* to the classification outcome and will not be redundant. We can hence interpret its results as pointing to multiple QTLs whose **combined inheritance** best explains the phenotype segregation. Alternatively, we might view each selected *feature* as being a useful marker for genomic selection.

A final stage can occur when assessing *features* selected from 'call' (SNPs and indels) and 'depth' (CNVs) analyses. Referred to as ***integration***, this step involves running sPLS-DA using the features that were selected when run separately for the 'call' and 'depth' analyses. Features selected during this step are the most informative with respect to classifying samples, and can point to potential instances where **combined inheritance** of SNPs, indels, and CNVs best explains the phenotype segregation. In many instances, we might expect ***integration*** to select features primarily from the 'depth' analysis, which suggests that CNV occurrence may be more associated with the phenotype segregation than SNPs or indels; the opposite may be true in other instances.

When plotting, psQTL converts BER into Balanced Accuracy (BA), which ranges from `1` (i.e., prediction result is perfectly correct) to `0` (i.e., prediction result is no better than random chance). This allow for intuitive interpretation of plots at a glance -- segregation statistics should *peak* in QTLs and decline to `0` in uninteresting regions. When variants segregate between groups within a given window region, we expect the BA value to be elevated compared to regions where no segregation occurs.

**Note that the sPLS-DA functionality of psQTL should be considered *experimental*. It is likely that its behaviour will change over time, and the veracity of its results have not yet been validated.**

# Median-normalised coverage for CNV prediction
Median-normalised coverage is a method employed by psQTL to detect CNVs using a relatively simple metric. After summing the number of reads that align to each position within non-overlapping window regions, the median depth value of each chromosome within each sample is determined. For each sample, their depth values are divided by the median calculated from that chromosome to give the median-normalised coverage.

Using this method, regions without CNV will have a median-normalised depth of `1`. Deletions appear as values lower than `1`, with a hemizygous deletion in a diploid appearing as `0.5` for example, and complete deletion will have a value of approximately `0`. Alternatively, duplications register as additional allele numbers for each approximate `1 / ploidy` increase in this value.

Hence, psQTL can calculate the approximate number of alleles for each window position of each sample. It encodes this within a VCF-*like* file, where each sample is given a `GT` value whose summed value equals the allele copy number. Non-CNV regions will have a summed value equal to their ploidy level e.g., a diploid will show a value of `1/1` whereas a tetraploid would instead appear as `1/1/1/1`. The same segregation statistics can apply to this data as we use when looking at variant calls as coming from *bcftools* or *GATK* for example.

You might notice that psQTL predicts CNVs using a relatively simple system, especially compared to many other software that explicitly intend to predict CNVs. psQTL's system doesn't need to be perfect, since it can rely upon consensus among our two groups. If segregation for a CNV exists at a given window position, we should expect there to be a trend where one group has lower allele copy estimates in its samples when compared to the other group. psQTL looks for this trend in the data rather than working with the individually calculated allele copy numbers, which lets us flexibly identify CNVs without reliance on complicated and computationally-intensive procedures.

# Median-normalised coverage for plotting
When plotting, the median-normalised coverage values are used in their form just prior to encoding them into VCF-*like* format. At this point, each sample has a coverage value for each window region.

For plotting, a solid line is used to depict the *group's median*, which is the median of all the sample values within that group, at each position. Also depicted is the Q1-Q3 range as a shaded region bordering the line. For this, we calculate the *group's Q1* and the *group's Q3* values, which are the Q1 and Q3 of the sample values within that group.

As such, you should interpret the coverage plots as being akin to a boxplot which moves from window to window.

# References
[1. Evaluation of nine statistics to identify QTLs in bulk segregant analysis using next generation sequencing approaches](https://doi.org/10.1186/s12864-022-08718-y)

[2. Local PCA Shows How the Effect of Population Structure Differs Along the Genome](https://doi.org/10.1534/genetics.118.301747)
