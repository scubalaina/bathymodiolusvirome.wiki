## Here are the basic steps with each recommended tool or tools.

The first three steps 

### 1. Trim for quality
       BBMap bbduk
### 2. Remove adaptors and PhiX174 spike
       BBMap bbduk
### 3. Remove contaminating (i.e., host) DNA
       BBMap bbduk
### 4. Assemble
       metaSPAdes

Here is the exact code I used for each step explained. After each command, I write what it specifies. 

### 1. Remove adaptors and PhiX174 spike.

`module load bowtie2`
`module load samtools`
`module load bamtools`

To remove adaptors:
`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh -Xmx1G threads=1 overwrite=t in=3C_S39_L008_R1_001.fastq.gz in2=  3C_S39_L008_R2_001.fastq.gz ref=/fs/project/PAS1117/bioinformatic_tools/bbmap/resources/adapters.fa ktrim=r k=23 mink=11 hdist=1 out=stdout.fq outm=3C_trimmed_adapterTrimmingMatched.fq.gz outs=3C_trimmed_adapterTrimmingSingletons.fq.gz refstats=3C_trimmed_adapterTrimming.stats statscolumns=5| `

Explained: Please read the [BBDuk Guide](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/) to understand the code exactly. For specifics, the adapters file I used was from the Sullivan Lab. The trimming was performed from the right (ktrim=r), with a kmer size of 23 (k=23), and a minimum kmer size of 11 stored at the ends of reads. The hamming distance was set to 1 (hdist=1).

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh (the tool) -Xmx1G (sets memory) threads=1 (sets threads) overwrite=t in=3C_S39_L008_R1_001.fastq.gz (read 1 sequence file) in2=3C_S39_L008_R2_001.fastq.gz (read 2 sequence file) ref=/fs/project/PAS1117/bioinformatic_tools/bbmap/resources/adapters.fa (adaptors file) ktrim=r (trim adaptors from the right) k=23 (kmer size of 23) mink=11 (on ends of reads, kmer size of 11) hdist=1 (hamming distance) out=stdout.fq (output file, contained trimmed reads with out adapter reads) outm=3C_trimmed_adapterTrimmingMatched.fq.gz (trimmed reads that matched adapter sequences) outs=3C_trimmed_adapterTrimmingSingletons.fq.gz (trimmed reads that did not match adapter sequences, but their mate failed the quality trimming) refstats=3C_trimmed_adapterTrimming.stats statscolumns=5 (statistics file of read trimming and mapping)| `


To remove phix174 spike, and include another quality trimming step:
`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh -Xmx1G threads=1 interleaved=true overwrite=t in=stdin.fq ref=/fs/project/PAS1117/bioinformatic_tools/bbmap/resources/phix174_ill.ref.fa.gz out=stdout.fq outm=3C_trimmed_phixmatches.fq.gz outs=3C_trimmed_phixSingletons.fq.gz k=31 hdist=1 refstats=3C_trimmed_PhiXFiltering.stats statscolumns=5 | `

Explained: Again, read the bbmap manual. 

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh -Xmx1G threads=1 interleaved=true (means the paired reads are in a single file) overwrite=t in=stdin.fq (input file from the trimming and adapter removal is the input) fastawrap=10000 (lines in output fasta file will be 10000 characters long) out=3C_trimmed_interleaved_PAIRED.fq.gz (main output file, reads that do not contain the phix174 (aka they didn't match the phix174 spike) outm=3C_trimmed_qc_failed.fq.gz (reads that matched the phix174 spike) outs=3C_trimmed_SINGLETONS.fq.gz (reads that didn't match the phix174 spike but their mate read did) minlength=30 (minimum length of reads in base pairs) qtrim=rl (quality trim reads from the left and the right) maq=20 (minimum average quality, discards all reads with average quality below 20) maxns=0 (maximum number of servers) overwrite=t stats=3C_trimmed_qualTrimming.stats statscolumns=5 trimq=14 (trim quality minimum of 14) qtrim=rl (trim for quality from right and left)`

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 interleaved=true overwrite=t ref=/fs/project/PAS1117/bioinformatic_tools/hg19_main_mask_ribo_animal_allplant_allfungus.fa in=3C_trimmed_interleaved_PAIRED.fq.gz outm=3C_trimmed_interleaved_PAIRED_human.fq.gz outu=3C_trimmed_interleaved_PAIRED_clean.fq.gz nodisk`
`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 overwrite=t ref=/fs/project/PAS1117/bioinformatic_tools/hg19_main_mask_ribo_animal_allplant_allfungus.fa in=3C_trimmed_SINGLETONS.fq.gz outm=3C_trimmed_SINGLETONS_human.fq.gz outu=3C_trimmed_SINGLETONS_clean.fq.gz nodisk`
