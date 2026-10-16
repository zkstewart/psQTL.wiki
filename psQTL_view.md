The command-line usage shown here assumes Option 2 was used to obtain the software, as described at the [Installing psQTL](https://github.com/zkstewart/psQTL/wiki/Installing-psQTL) page. Note that program invocation is different if you obtain psQTL through conda, dropping the initial `python` and the `.py` file suffix.

For example, `python psQTL_view.py -h` becomes `psQTL_view -h`. Keep this in mind when reading the following instructions.

# psQTL_view

This script gives you an overview of a working directory at any stage of the pipeline. It never modifies anything, so it's always safe to run. `psQTL_prep.py view` produces the same overview.

```
usage: psQTL_view.py [-h] -d WORKINGDIRECTORY [--run RUN] [--meta METADATAFILE] [-v]

psQTL_view.py presents an overview of a psQTL working directory. By default, it shows the input files prepared by psQTL_prep.py alongside a summary of each analysis run, where every run holds the
psQTL_proc.py statistics and psQTL_post.py outputs generated for one particular metadata grouping. Specify --run or --meta to instead see the samples, statistics, and outputs of a single run.

options:
  -h, --help            show this help message and exit
  -d WORKINGDIRECTORY   Specify the location where the analysis is being performed
  --run RUN             Optionally, specify an analysis run to view in detail by its number (e.g., '2' or 'run2')
  --meta METADATAFILE   Optionally, specify a metadata file to view the analysis run whose groups match it in detail
  -v, --version         show program's version number and exit
```

## Viewing a working directory
Running `python psQTL_view.py -d /location/of/your/working/directory` first presents the files prepared by `psQTL_prep.py`, along with any potential issues it detects. See the [view section of the psQTL_prep page](https://github.com/zkstewart/psQTL/wiki/psQTL_prep#view) for an explanation of that part of the output.

It then summarises each **analysis run**. Every time `psQTL_proc.py` is given a new grouping of samples, it creates a numbered run folder (`runs/run1`, `runs/run2`, ...) to hold the results for that grouping. See the [Rerunning parts of psQTL](https://github.com/zkstewart/psQTL/wiki/Rerunning-parts-of-psQTL#changing-your-metadata) page for why you might want more than one. An example of this part of the output is shown below.

```
# Analysis runs:
run1: group1 n=21, group2 n=49; metadata from '/location/of/your/metadata.tsv'; created 2026-10-16 22:43:44 [default]
    ED: call (alleles, genotypes), depth | sPLS-DA: call, depth | post outputs: 1
run2: group1 n=21, group2 n=29; metadata from '/location/of/your/F052_metadata.tsv'; created 2026-10-16 22:43:51
    ED: call (alleles, genotypes) | sPLS-DA: none | post outputs: 1
Use 'psQTL_view.py -d /location/of/your/working/directory --run <number>' to see the samples and outputs of a run
Use --run or --meta with psQTL_proc.py and psQTL_post.py to choose which run to work with; the [default] run is used if neither is given
```

Each run shows how many samples are in each group, which metadata file it was created from, which statistics have been calculated, and how many `psQTL_post.py` outputs have been written into it. The `[default]` run is the one `psQTL_proc.py` and `psQTL_post.py` will use if you don't specify `--run` or `--meta`. If a run's original metadata file has been edited since the run was created, it is flagged as `(since modified)`; the run itself is unaffected since it keeps its own copy of the metadata.

## Viewing a single run
Running `python psQTL_view.py -d /location/of/your/working/directory --run 2` presents the details of that run, including the full list of samples in each group, which input samples were left out of the run, the location of each statistics file, and the plots and reports written into the run's `post` folder. You can instead specify `--meta yourMetadata.tsv` to view whichever run matches that metadata file.
