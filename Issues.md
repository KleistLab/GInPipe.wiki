This page will be updated with known pipeline errors and warning and suggest ways to solve them.

### 1 Reference header

If header of a reference sequence contains whitespaces it will lead to both Minimap2 and the pipeline scripts to truncate the reference name at first whitespace to access the mapping region. For example, if the reference name is: 

```
>REFERENCE NAME
```

the header the pipeline will be working with and displaying will be:

```
>REFERENCE
```

To preserve the correct reference name remove whitespaces from header for example like this:

```
>REFERENCE_NAME
```

### 2 R_e estimation space

Sometimes the last pipeline step - computation of effective reproduction number - may fail due to lack vector space. This is an R0 package issue and can be resolved by reducing the number of simulations. In computeRe.R at:

```
td <- est.R0.TD(as.numeric(unlist(round(input.table$smoothMedian))),GT=GT,t=input.table$date,nsim=8000)
```
set **nsim** parameter to a lower value.


### 3 devtools/testthat: object 'testthat_print' not found

This issue encountered, but did not cause an error. Suggested solution can be found at https://github.com/r-lib/rlang/issues/1112 and https://github.com/r-lib/devtools/issues/2309.


### 4 Absent input files

If the following error is printed:

```
WorkflowError:
MissingInputException: Missing input files for rule ...
```

check if the paths to input files are set correctly: 

- If no **--directory/-d** parameter and no **--snakefile** parameter is used in Snakemake call, go to pipeline directory. Moreover, the path to input should be either relative to directory where the GInPIpe file is located, or absolute;
- If the **--directory/-d** parameter is given, input file path should be either absolute or relative to the given working directory.

