# Background
Here, we will use Blast to pull out a specific gene from the set of annotated genes from an isolate assembly.

Most assemblers, including **Bakta**, produce a `.ffn` file, which is a FASTA file with all of the nucleotide sequences for all genes annotated for that isolate. We will first turn this file into a Blast database, and then search this database using a query sequence (i.e., our gene of interest).

# Installing Required Packages

Required packages: blast+ (latest version)

The easiest way to get Blast+ for the command line is to use **conda**. This tutorial assumes you already have **conda** installed.

```
# Create new conda environment for blast:
conda create --name blast-env

# Activate your blast environment:
conda activate blast-env

# Then install Blast+ (latest version):
conda install blast
```

# Data setup
We will need an isolate list containing the names of our isolates, one isolate per line:
```
isolate_1
isolate_2
isolate_3
...
```


