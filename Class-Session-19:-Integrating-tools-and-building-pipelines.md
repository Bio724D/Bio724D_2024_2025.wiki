## Learning goals

* Unix commands / tools:
  * `find`
  * `xargs`
  * `parallel`

* Learn how to construct a shell based bioinformatics pipeline that integrates multiple tools and data types


## Slides and other materials
* [Slides: Unix wrap up](https://github.com/Bio724D/Bio724D_2024_2025/blob/main/slides/19_Unix_wrapup.pdf)
* [Unix Pipeline Building](https://bio724d.github.io/Bio724D_2024_2025/19_Unix_integration.html)
   
   * See also our lecture notes from the fall semester on [Building an R pipeline for text parsing](https://bio724d.github.io/Bio724D_2024_2025/09_application_of_controlflow_and_functions.html)
   * Simple pipeline implemented in class -- execute in the `genomic` conda environment after install seqkit, mafft, and FastTree (`conda install -c bioconda mafft seqkit fasttree`) 
     * [`conductor.sh`](https://github.com/Bio724D/Bio724D_2024_2025/blob/main/code_examples/conductor.sh) -- test as `bash conductor.sh Crtyp_gene_species_id_list.csv` (see data file below)
     * [`get_sequences.sh`](https://github.com/Bio724D/Bio724D_2024_2025/blob/main/code_examples/get_sequences.sh)
     * [`combine_sequences.sh`](https://github.com/Bio724D/Bio724D_2024_2025/blob/main/code_examples/combine_sequences.sh)
     * [`align_sequences.sh`](https://github.com/Bio724D/Bio724D_2024_2025/blob/main/code_examples/align_sequences.sh)
     * [`build_trees.sh`](https://github.com/Bio724D/Bio724D_2024_2025/blob/main/code_examples/build_trees.sh)


## Data for examples

   * [Cryptococcus gene list](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/Crypto_gene_species_id_list.csv)
   * Cryptococcus Protein FASTA files
     * [Cryptococcus neoformans H99 Annotated Proteins](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansH99_AnnotatedProteins.fasta)
     * [Cryptococcus deneoformans JEC21 Annotated Proteins](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansJEC21_AnnotatedProteins.fasta)
     * [Cryptococcus gattii WM276 Annotated Proteins](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CgattiiWM276_AnnotatedProteins.fasta)


## Readings and videos

* [Software Carpentry, The Unix Shell: Finding things (Chapter 07)](https://swcarpentry.github.io/shell-novice/07-find.html)
* [Merriman lab: GNU Parallel overview](https://merrimanlab.github.io/post/2020-10-19-parallel/)


## Problem Set

* [Problem Set 19](https://bio724d.github.io/Bio724D_2024_2025/problem_set_19.html), **due 24 February 2025**
   * Please use the [ProblemSet_template.qmd](https://github.com/Bio724D/Bio724D_2024_2025/raw/main/templates/ProblemSet_template.qmd).
   * [example_images.zip](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/example_images.zip) for use with the problem set.


