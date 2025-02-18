## Learning goals

* Unix commands / tools:
  * `find`
  * `xargs`
  * `parallel`

* Learn how to construct a shell based bioinformatics pipeline that integrates multiple tools and data types


## Slides and other materials

* [Unix Pipeline Building](https://bio724d.github.io/Bio724D_2024_2025/19_Unix_integration.html)
   
   * See also our lecture notes from the fall semester on [Building an R pipeline for text parsing](https://bio724d.github.io/Bio724D_2024_2025/09_application_of_controlflow_and_functions.html)

## Data for examples

   * Cryptococcus Protein FASTA files
     * [Cryptococcus neoformans H99 Annotated Proteins](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansH99_AnnotatedProteins.fasta)
     * [Cryptococcus deneoformans JEC21 Annotated Proteins](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansJEC21_AnnotatedProteins.fasta)
     * [Cryptococcus gattii WM276 Annotated Proteins](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CgattiiWM276_AnnotatedProteins.fasta)

   * GFF files
     * [Cryptococcus neoformans H99 GFF](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansH99.gff)
     * [Cryptococcus deneoformans JEC21 GFF](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansJEC21.gff)
     * [Cryptococcus gattii WM276 GFF](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CgattiiWM276.gff)

   * Genome FASTA files
     * [Cryptococcus neoformans H99 FASTA](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansH99_Genome.fasta)
     * [Cryptococcus deneoformans JEC21 FASTA](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CneoformansJEC21_Genome.fasta)
     * [Cryptococcus gattii WM276 FASTA](https://github.com/Bio724D/Bio724D_2024_2025/raw/refs/heads/main/data/FungiDB-68_CgattiiWM276_Genome.fasta)

## Readings and videos

* [Software Carpentry, The Unix Shell: Finding things (Chapter 07)](https://swcarpentry.github.io/shell-novice/07-find.html)
* [Merriman lab: GNU Parallel overview](https://merrimanlab.github.io/post/2020-10-19-parallel/)


## Problem Set

* [Problem Set 19](https://bio724d.github.io/Bio724D_2024_2025/problem_set_19.html), **due 24 February 2025**
   * Please use the [ProblemSet_template.qmd](https://github.com/Bio724D/Bio724D_2024_2025/raw/main/templates/ProblemSet_template.qmd).


