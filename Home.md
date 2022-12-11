# Part 1: Set Up

The first thing I did was create an analysis folder for myself and make a symbolic link to the test 4 data in that folder. To do this, I used the following commands, starting in `/lustre/isaac/proj/UTK0208/test4/analysis/`

```
mkdir rrobrech
cd rrobrech
mkdir 0_raw_data
cd 0_raw_data
ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*.fastq .
```

# Part 2: FastQC

Data in hand, it was time to check out the quality with FastQC. First, I made a new folder for that under /lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/:

```
mkdir 1_fastqc
cd 1_fastqc
```

Here, I had to create a submission script to run the fastqc in ISAAC. In a file called `fastqc.qsub`:

```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:30:00

module load fastqc

fastqc /lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/0_raw_data/*.fastq
```

I submitted the script using:

```
sbatch fastqc.qsub
```


# Part 3: STAR

Alright, now it's STAR time! First thing first, I made a new folder in `/lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/`:

```
mkdir 2_star
cd 2_star
```

As instructed, I used the peach genome as reference. This has already been indexed and can be found under `/lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_idx`. I made a symbolic link to it, and to the original `.fastq` files:

```
ln -s /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx .
ln -s ../0_raw_data/*.fastq .
```

Before writing the script, I made a file that contained the names of all the `.fastq` files:

```
ls *.fastq > filenames.txt
```

Now, for the script. In a file named `starCount.qsh`, I entered the following:

```
#!/bin/bash
#SBATCH -J star-mapTA
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --array=1-12
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rrobrech@vols.utk.edu

module load star

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"

outprefix=$(echo $readonefile | sed 's/.fastq//')
echo "outprefix is $outprefix"

time \
STAR \
--genomeDir STAR_gtf_idx \
--runThreadN 8 \
--readFilesIn $readonefile \
--readFilesCommand zcat \
--outFileNamePrefix $outprefix \
--outSAMtype BAM SortedByCoordinate \
--quantMode TranscriptomeSAM GeneCounts
```

Then, I ran the script:

```
sbatch starCount.qsh
```

This produced a number of files, the most important of which are