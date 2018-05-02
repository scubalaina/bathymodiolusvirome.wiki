Scaffolds (or contigs) were not binned prior to detecting viral sequences because many scaffolds already encode entire viral genomes (typically ranging from 1kb-1.5Mb). So the input of the tools for the following steps are the resulting scaffolds/contigs from an assembly.

1. Viral detection
2. Filtration based on size and circularity of viral sequence
3. Verification of viral sequence

### 1. Viral detection

**Tools: VirSorter and VirFinder**


**VirSorter** (Roux et al., 2015): A CyVerse Discovery application that detects viral sequences based on gene content. Instructions for use are [here](https://www.protocols.io/view/Identifying-Viral-Sequences-Using-VirSorter-Cyvers-eyjbfun).


**VirFinder** (Ren et al., 2017): An R package that detects viral sequences based on kmer signatures. Directions for installation and use are [here](https://github.com/jessieren/VirFinder).

In theory, VirFinder should detect all the same sequences VirSorter detects and then some more since it is not restricted to sequences that encode a minimum of three genes (as VirSorter does). However, this is not always the case. So I apply both tools to the scaffolds and then pool together the sequences detected from both tools.

### 2. Filtration based on size and circularity of viral sequence
For downstream analyses, I keep viral sequences that are greater than 5kb. I also keep all sequences that are detected as viral and circular even if they are less than 5kb because they represent complete viral genomes. 

### 3. Verification of viral sequence

**Contig Annotation Tool** (CAT): A pipeline that robustly classifies a contig (or any sequence) based on the average taxonomic class of annotated genes on the sequence. Instructions for pipeline via GitHub are [here](https://github.com/dutilh/CAT).

Crazy enough, there is always chance, albeit slim, that VirSorter and VirFinder may falsely detect a sequence as viral. To further ensure or verify a sequence is viral, I then apply CAT to the filtered sequences to see which encode mostly viral genes rather than cellular genes. I then keep those sequences that were are classified as viral for downstream analyses.