### Processing reads and assembly

Here are the main steps.
1. Remove adaptors, PhiX174 spike
2. Trim for quality
3. Remove reads matching human genome sequences, except those conserved across all domains of life
4. Remove reads matching study-specific host-associated DNA (optional)
5. Assemble

The code for these steps can be piped. I have written them separately to explain each step. 





### 1. Remove adaptors and Phi X 174 spike

Below is the code used to remove adaptors and PhiX174 spike. The tools **bowtie2**, **samtools**, **bamtools**, and **bbduk** from bedtools were used.

`module load bowtie2

module load samtools

module load bamtools

/your/file/path/bbduk.sh -Xmx1G threads=1 overwrite=t in=read1.fastq.gz in2=read2.fastq.gz ref=/path/to/file/with/adaptors/adaptors.fa ktrim=r k=23 mink=11 hdist=1 out=stdout.fq outm=name_of_file_with_reads_matching_adapters_adaptorTrimmingMatched.fq.gz outs=singleton_reads_that_failed_mate_pair_but_adaptors_removed.fq.gz refstats=name_of_file_with_adaptor_trimming_stats.stats statscolumns=5| 

/your/file/path/bbduk.sh -Xmx1G threads=1 interleaved=true overwrite=t in=stdin.fq ref=/file/path/to/phix174spike/phix174_ill.ref.fa.gz out=stdout.fq outm=name_of_file_with_reads_adaptors_trimmed_but_matches_phix174_spike.fq.gz outs=name_of_file_with_singleton_reads_which_failed_mate_pairing_but_have_no_adaptors_or_phix174.fq.gz k=31 hdist=1 refstats=name_of_file_with_stats_on_removing_phix174.stats statscolumns=5 `


### 2. Trim for quality

Below is the code to trim for quality using **BBDuk**. Please adjust the parameters as you like.

`/your/file/path/bbduk.sh -Xmx1G threads=1 interleaved=true overwrite=t in=file_paired_reads_adaptors_and_phix174_removed.fq fastawrap=10000 out=file_paired_reads_adaptors_and_phix174_removed_passed_quality_trim.fq.gz outm=file_reads_adaptors_and_phix174_removed_failed_quality_trim.fq.gz outs=file_reads_adaptors_and_phix174_removed_passed_quality_trim_but_mate_pair_didnt_SINGLETON_reads.fq.gz minlength=30 qtrim=rl maq=20 maxns=0 overwrite=t stats=file_of_quality_trimming.stats statscolumns=5 trimq=14 qtrim=rl`

### 3. Remove reads matching human genome sequences, except those conserved across all domains of life 

Below is the code to remove human genomic sequences using **BBMap** from bedtools, we used a HG19 sequence fasta file that had masked sequences conserved across all life, with the cutoffs and parameters I used. Please, of course, adjust these to your preference. The first part of the code is for the paired reads (which had the adaptors and phix174 spike removed). Singleton reads (which had the adaptors and phix174 spike removed) have to be processed separately, but you should keep them for the assembly later.

The paired-end code with mate pairs interleaved into one file
`/your/file/path/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 overwrite=t ref=/file/path/to/human_genome_19/hg19_main_mask_ribo_animal_allplant_allfungus.fa in=name_of_file_with_adaptors_and_phix174_removed_passed_quality_trim_interleaved_PAIRED_reads.fq.gz outm=name_of_file_with_reads_which_the_adaptors_and_phix174_removed_and_passed_quality_trim_but_matched_HG19_sequences.fq.gz outu=name_of_file_with_reads_which_the_adaptors_and_phix174_and_passed_quality_trim_and_HG19_sequences_were_removed_interleaved_PAIRED_reads.fq.gz nodisk`

The singletons code...
`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 overwrite=t ref=/fs/project/PAS1117/bioinformatic_tools/hg19_main_mask_ribo_animal_allplant_allfungus.fa in=name_of_file_with_reads_which_the_adaptors_and_phix174_removed_and_passed_quality_trim_SINGLETON_reads.fq.gz outm=name_of_file_with_reads_which_the_adaptors_and_phix174_removed_and_passed_quality_trim_but_matched_HG19_sequences_SINGLETON_reads.fq.gz outu=name_of_file_with_reads_which_the_adaptors_and_phix174_removed_and_passed_quality_trim_and_HG19_sequences_were_removed_SINGLETON_reads.fq.gz nodisk`

### 4. Remove reads matching study-specific host DNA (optional)

Below is the code to remove host DNA specific to your study using **BBMap**. You might consider skipping this step if you're concerned about removing reads that might reveal virus-host interactions (i.e. matching CRISPR spacers, auxiliary metabolic genes, etc.). On the other hand, removing these reads may improve the speed of the assembly and consume fewer computational resources. You must create this host DNA reference fasta file on your own. In my case, I concatenated all mussel genomes from NCBI with the bacterial symbiont genomes into one reference fasta file to remove reads matching these sequences.


The paired-end code...

`/your/file/path/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 overwrite=t ref=/file/path/to/custom/made/host_DNA_file.fa in=name_of_file_with_adaptors_trimmed_phix174_removed_passed_quaility_trim_HG19_removed_interleaved_PAIRED_reads.fq.gz outm=name_of_file_with_adaptors_trimmed_phix174_removed_passed_quaility_trim_HG19_removed_but_matched_hostDNA_PAIRED_read.fq.gz outu=name_of_file_with_adaptors_trimmed_phix174_removed_passed_quaility_trim_HG19_removed_hostDNA_removed_interleaved_PAIRED_reads.fq.gz nodisk`


The singleton code...
`/your/file/path/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 overwrite=t ref=/file/path/to/custom/made/host_DNA_file.fa in=name_of_file_with_adaptors_trimmed_phix174_removed_passed_quaility_trim_HG19_removed_SINGLETON_reads.fq.gz outm=name_of_file_with_adaptors_trimmed_phix174_removed_passed_quaility_trim_HG19_removed_but_matched_hostDNA_SINGLETON_reads.fq.gz outu=name_of_file_with_adaptors_trimmed_phix174_removed_passed_quaility_trim_HG19_removed_hostDNA_removed_SINGLETON_reads.fq.gz nodisk`


### 3. Assemble

While there are many assemblers out there, metaSPAdes has been benchmarked as the optimal assembler of viral genomes from metagenomic sequences (Roux, S., et al., (2017). Benchmarking viromics: an in silico evaluation of metagenome-enabled estimates of viral community composition and diversity. PeerJ, 5, e3817.). metaSPAdes requires a bit more memory than other assemblers, and as the authors of the benchmarking paper suggests, using multiple assemblers may improve the recovery of viral genomes. Thus, I recommend using multiple assemblers, if possible. You can always dereplicate redundant scaffolds/contigs resulting from different assemblies on the same dataset.

Here is the code to assemble with metaSPAdes. 1500 Gb of memory was requested to assemble these reads.

`/your/file/path/to/SPAdes/spades.py -t 48 -m 1500 -o output_directory_of_assembly -12 /your/file/path/paired_processed_reads_from_previous_steps.fq -s /your/file/path/singleton_reads_processed_from_previous_steps.fq`