# Possible scenarios
You've run psQTL, had a look at your results, and wanted to go back and change some decision you made along the way. There's a few reasons why you might want to do this:
1. You've got a different VCF where you called variants with an alternative method, and you want to see what the results look like using that.
2. You've updated your metadata to include, exclude, or reclassify the grouping of samples.
3. You want to see what your CNV predictions look like using a different `--windowSize` value during `psQTL_prep.py`.

Regardless, you might find yourself not wanting to re-run the entire psQTL suite from start to finish to modify these details. Although psQTL doesn't make this effortless for you, I hope you'll find the details in this page useful if needed.

# Changing the VCF for variant calls
If you want to try psQTL with a different VCF, you might want to avoid having to recompute all of the `psQTL_prep.py depth` analysis files. Here is what you can do:

- Remove the `psQTL_call*` files in the main analysis directory.
- From within the `splsda` subfolder, remove the `psQTL_call*` and `psQTL_integrative*` files.
- Re-run `psQTL_prep.py initialise -d /location/of/your/working/directory --fvcf yourNewVariantsFile.vcf` to provide psQTL with the new VCF file.

After doing this, you can rerun whatever `psQTL_proc.py` commands you previously performed and you'll be ready to produce new plots with the revised VCF file.

# Changing your metadata
If you've changed your metadata, all the results from `psQTL_proc.py` onwards will change as a result. To accommodate this change in an existing folder, what you'll need to do is:

- Remove the `psQTL_depth*` and `psQTL_call*` files in the main analysis directory.
- Remove the `splsda` subfolder or just wipe its contents.
- Re-run `psQTL_prep.py initialise -d /location/of/your/working/directory --meta yourNewMetadataFile.tsv` to provide psQTL with the new metadata file.

Note that you should change the file name of your metadata file, or else psQTL will not recognise that the metadata needs to be updated.

After doing this, you can rerun whatever `psQTL_proc.py` commands you previously performed and you'll have an analysis folder set up for your data.

# Changing your window size
If you want to generate CNV predictions with a different window size, you can skip several steps by doing the following:

- Remove the `psQTL_depth*` files in the main analysis directory.
- From within the `splsda` subfolder, remove the `psQTL_depth*` and `psQTL_integrative*` files.
- From within the `depth` subfolder, remove the `psQTL_depth.vcf.gz` and `psQTL_depth.vcf.gz.ok` files.

Now you can re-run your original `psQTL_prep.py depth` command with modified `--windowSize` variable and it will produce new binned depth files and generate a new `depth/psQTL_depth.vcf.gz` file for use with subsequent `psQTL_proc.py` commands.
