## Here are the basic steps with each recommended tool or tools.

### 1. Remove adaptors and PhiX174 spike.
       BBMap
### 2. Trim for quality
       BBMap
### 3. Remove contaminating DNA
       BBMap
### 4. Assemble
       metaSPAdes

Here is the exact code I used for each step.

### 1. Remove adaptors and PhiX174 spike.

`#PBS -N 3C_rmv_adaptors_rmv_Phix174_rmv_HG19_quality_trim`
`#PBS -m bea`
`#PBS -M alainarw94@gmail.com`
`#PBS -j oe`

`#PBS -l nodes=1:ppn=12`
`#PBS -l mem=50GB`
`#PBS -l walltime=48:0:0`
`cd /fs/project/PAS1117/Mussel_Viromes/20180202`
`module load bowtie2`
`module load samtools`
`module load bamtools`

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh -Xmx1G threads=1 overwrite=t in= 3C_S39_L008_R1_001.fastq.gz in2=  3C_S39_L008_R2_001.fastq.gz ref=/fs/project/PAS1117/bioinformatic_tools/bbmap/resources/adapters.fa ktrim=r k=23 mink=11 hdist=1 out=stdout.fq outm=3C_trimmed_adapterTrimmingMatched.fq.gz outs=3C_trimmed_adapterTrimmingSingletons.fq.gz refstats=3C_trimmed_adapterTrimming.stats statscolumns=5| `

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh -Xmx1G threads=1 interleaved=true overwrite=t in=stdin.fq ref=/fs/project/PAS1117/bioinformatic_tools/bbmap/resources/phix174_ill.ref.fa.gz out=stdout.fq outm=3C_trimmed_phixmatches.fq.gz outs=3C_trimmed_phixSingletons.fq.gz k=31 hdist=1 refstats=3C_trimmed_PhiXFiltering.stats statscolumns=5 | `

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbduk.sh -Xmx1G threads=1 interleaved=true overwrite=t in=stdin.fq fastawrap=10000 out=3C_trimmed_interleaved_PAIRED.fq.gz outm=3C_trimmed_qc_failed.fq.gz outs=3C_trimmed_SINGLETONS.fq.gz minlength=30 qtrim=rl maq=20 maxns=0 overwrite=t stats=3C_trimmed_qualTrimming.stats statscolumns=5 trimq=14 qtrim=rl`

`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 interleaved=true overwrite=t ref=/fs/project/PAS1117/bioinformatic_tools/hg19_main_mask_ribo_animal_allplant_allfungus.fa in=3C_trimmed_interleaved_PAIRED.fq.gz outm=3C_trimmed_interleaved_PAIRED_human.fq.gz outu=3C_trimmed_interleaved_PAIRED_clean.fq.gz nodisk`
`/fs/project/PAS1117/bioinformatic_tools/bbmap/bbmap.sh -Xmx48G threads=12 minid=0.95 maxindel=3 bwr=0.16 bw=12 quickmatch fast minhits=2 overwrite=t ref=/fs/project/PAS1117/bioinformatic_tools/hg19_main_mask_ribo_animal_allplant_allfungus.fa in=3C_trimmed_SINGLETONS.fq.gz outm=3C_trimmed_SINGLETONS_human.fq.gz outu=3C_trimmed_SINGLETONS_clean.fq.gz nodisk`
