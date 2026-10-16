# Possible scenarios
You've run psQTL, had a look at your results, and wanted to go back and change some decision you made along the way. There's a few reasons why you might want to do this:
1. You've updated your metadata to include, exclude, or reclassify the grouping of samples.
2. You've got a different VCF where you called variants with an alternative method, and you want to see what the results look like using that.
3. You want to see what your CNV predictions look like using a different `--windowSize` value during `psQTL_prep.py`.

Regardless, you might find yourself not wanting to re-run the entire psQTL suite from start to finish to modify these details. The details in this page should help.

# Changing your metadata
psQTL is designed for this. The variant calls (`call`) and CNV predictions (`depth`) made by `psQTL_prep.py` do not depend on your metadata, so they never need to be redone. Only the segregation statistics calculated by `psQTL_proc.py` depend on how your samples are grouped, and these are stored in an **analysis run** folder that is specific to that grouping.

To analyse a different grouping of samples, provide the new metadata file to `psQTL_proc.py` with `--meta`:

```
python /location/of/psQTL_proc.py ed -d psqtl_analysis -i call depth --meta reclassified_metadata.tsv
python /location/of/psQTL_proc.py splsda -d psqtl_analysis -i call depth --meta reclassified_metadata.tsv --threads 12
```

psQTL will create a new run folder (e.g., `psqtl_analysis/runs/run2`) to hold these results, leaving your earlier results in `runs/run1` untouched. You can then plot or report on either run by telling `psQTL_post.py` which one you want, either by its number or by giving the same metadata file again:

```
python /location/of/psQTL_post.py plot -d psqtl_analysis --run 1 ... -o original.pdf
python /location/of/psQTL_post.py plot -d psqtl_analysis --meta reclassified_metadata.tsv ... -o reclassified.pdf
```

You can do this as many times as you need, for example to analyse each family of a multi-family population separately with metadata subset to just that family's samples. Some details to note:
- Runs are matched by **which samples are in each group**, not by the metadata file's name. Re-sorting the file, or writing `1` instead of `group1`, will still find the same run. Editing a file in place to move samples between groups will create a new run the next time you use it.
- Each run keeps its own copy of the metadata it was created with (`runs/runN/metadata.tsv`), so it doesn't matter if you later edit, move, or delete your original file. You can give that copy to `--meta` if you want to reuse it.
- If you don't specify `--run` or `--meta`, psQTL uses the metadata you gave to `psQTL_prep.py initialise --meta`, or the only run if there is just one. If that's ambiguous, psQTL will stop and list the runs for you to choose from.
- Use `psQTL_view.py` to see what runs exist and which samples each one used. See the [psQTL_view](https://github.com/zkstewart/psQTL/wiki/psQTL_view) page for details.

## Working directories from earlier psQTL versions
psQTL versions before analysis runs were introduced wrote segregation statistics into the main analysis directory and its `splsda` subfolder. The first time you run `psQTL_proc.py` or `psQTL_post.py` with a newer version, these results are automatically moved into `runs/run1` alongside a copy of the metadata given to `psQTL_prep.py initialise`. psQTL will print a message when this happens. Nothing else in your directory is changed.

If you previously worked around this limitation by creating extra working directories with symbolic links to your `call` and `depth` folders, those directories will continue to work, but you no longer need to set things up that way.

# Changing the VCF for variant calls
If you want to try psQTL with a different VCF, you might want to avoid having to recompute all of the `psQTL_prep.py depth` analysis files. Here is what you can do:

- From within each `runs/runN` folder, remove the `psQTL_call*` files.
- From within each `runs/runN/splsda` subfolder, remove the `psQTL_call*` and `psQTL_integrative*` files.
- Re-run `psQTL_prep.py initialise -d /location/of/your/working/directory --fvcf yourNewVariantsFile.vcf` to provide psQTL with the new VCF file.

After doing this, you can rerun whatever `psQTL_proc.py` commands you previously performed and you'll be ready to produce new plots with the revised VCF file.

# Changing your window size
If you want to generate CNV predictions with a different window size, you can skip several steps by doing the following:

- From within each `runs/runN` folder, remove the `psQTL_depth*` files.
- From within each `runs/runN/splsda` subfolder, remove the `psQTL_depth*` and `psQTL_integrative*` files.
- From within the `depth` subfolder, remove the `psQTL_depth.vcf.gz` and `psQTL_depth.vcf.gz.ok` files.

Now you can re-run your original `psQTL_prep.py depth` command with modified `--windowSize` variable and it will produce new binned depth files and generate a new `depth/psQTL_depth.vcf.gz` file for use with subsequent `psQTL_proc.py` commands.
