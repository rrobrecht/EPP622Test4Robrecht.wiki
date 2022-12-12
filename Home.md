# Part 1: Set Up

The first thing I did was create an analysis folder for myself and make a symbolic link to the test 4 data in that folder. To do this, I used the following commands, starting in `/lustre/isaac/proj/UTK0208/test4/analysis/`

```
mkdir rrobrech
cd rrobrech
mkdir 0_raw_data
cd 0_raw_data
ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*.fastq .
```

To get the number of reads from each sample, I used the following command:

```
grep -c '@' *.fastq > readcounts.txt
cat readcounts.txt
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

Before writing the script that would map the RNAseq reads to the reference genome, I made a file that contained the names of all the `.fastq` files so I could make a task array:

```
ls *.fastq > filenames.txt
```

The task array will be used to run STAR on all `.fastq` files using just one script.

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
--outFileNamePrefix $outprefix \
--outSAMtype BAM SortedByCoordinate \
--quantMode TranscriptomeSAM GeneCounts
```

Then, I ran the script:

```
sbatch starCount.qsh
```

This produced a number of files, the most important of which for my purposes were the `Log.final.out` files and the `ReadsPerGene.out.tab` files. Starting with the stats of the run, I used the following code to determine the uniquely mapped reads %, % of reads mapped to multiple loci, % of reads mapped to too many loci, % of reads unmapped due to too many mismatches, % of reads unmapped due to being too short, % of reads unmapped due to other issues, and % of chimeric reads, respectively:

```
grep 'Uniquely mapped reads %' *Log.final.out
grep '% of reads mapped to multiple loci' *Log.final.out
grep '% of reads mapped to too many loci' *Log.final.out
grep '% of reads unmapped: too many mismatches' *Log.final.out
grep '% of reads unmapped: too short' *Log.final.out
grep '% of reads unmapped: other' *Log.final.out
grep '% of chimeric reads' *Log.final.out
```

Next, I needed to determine the number of reads assigned to some specific genes. I used the following code to generate the results in the accompanying excel doc:

```
grep 'Prupe.6G364900' *ReadsPerGene.out.tab
grep 'Prupe.1G531100' *ReadsPerGene.out.tab
grep 'Prupe.1G531400' *ReadsPerGene.out.tab
grep 'Prupe.1G549600' *ReadsPerGene.out.tab
```

Here, the second column of the file (the one after the gene name) indicates the total number of reads assigned to this gene, as this is single-end read data.


# Part 4: Salmon

To start, I made a new folder in `/lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/`:

```
mkdir 3_salmon
cd 3_salmon
```

Next, I made some symbolic links to the data and to the already indexed salmon reference genome:

```
ln -s ../0_raw_data/*.fastq .
ln -s /lustre/isaac/proj/UTK0208/rnaseq/raw_data/salmon_transcripts_index .
```

Similar to last time, we need our batch array to map every sample with one script. I copied it over to this folder:

```
cp ../2_star/filenames.txt .
```

Next up, the submission script to have salmon map the samples! In a new file called `salmon.qsh`:

```
#!/bin/bash
#SBATCH -J salmonTA
#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:20:00
#SBATCH --mem-per-cpu=8G
#SBATCH --array=1-12
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=rrobrech@vols.utk.edu

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"

quantdir=$(echo $readonefile | sed 's/.fastq/_quant/')
echo "quantdir is $quantdir"

time \
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i salmon_transcripts_index \
-l A \
-r $readonefile \
--validateMappings \
-o $quantdir \
--threads 8
```

Couple things to note about this script: It's been changed from the one used in lab to have a single `-r` flag instead of the `-1` and `-2` flags. This indicates that this is single-end data instead of paired-end data. Also, I used `-l A` instead of the `-l IU` we used in class, because this allows salmon to guess what kind of library this is on its own, and saves me the trouble of trying to figure that out.

Then, I ran the script with `sbatch`.

Next, I needed to pull out the results that are in my accompanying document. Starting with mapping rate:

```
grep 'Mapping rate' slurm*
```

The thing about salmon is that it organizes its output files for each sample into directories, which is cool for organizational purposes, but really annoying for grepping purposes. So, I will be doing a bit of setup to make it easier to grep. To start, I made a new directory in `/lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/3_salmon/`:

```
mkdir stats
```

Okay, now it's time to copy over the `meta-info.json` files, which contain the information we're looking for. Another annoying thing about salmon, all of these files are named the same thing! If I try to copy over this file from each of the results directories, I get an error because I would be rewriting the same file 11 times. I'm sure there's a better way to do this, but the workaround I've chosen to do is to make uniquely titled copies of these files in their directory of origin. For example, in `Badami_LB_400CH_Clone14_quant/`:

```
cd aux_info
cp meta_info.json meta_400_Clone14.json
```

Rinse and repeat for each of the twelve samples. Tedious, I know, but it gets the job done, and it makes the next step LOADS easier. In `/lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/4_salmon_again/stats`:

```
cp ../*Clone*_quant/aux_info/*Clone* .
```

Now all those files are in one folder, making grepping easier. To extract the data found in the supplementary file, the following commands were used:

```
grep 'num_alignments_below_threshold_for_mapped_fragments_vm' *.json
grep 'num_fragments_filtered_vm' *.json
grep 'num_decoy_fragments' *.json
grep 'num_dovetail_fragments' *.json
```

Okay, specific gene time! Same issue here, we have to move those files into one folder. In `/lustre/isaac/proj/UTK0208/test4/analysis/rrobrech/3_salmon/`:

```
mkdir genes
```

The files we want are in each of the samples' folders and are named `quant.sf`. Copies must be made that have unique names. For example, in `Badami_LB_400CH_Clone14_quant`:

```
cp quant.sf 400_Clone14_quant.sf
```

Now, in that `genes/` folder we just made:

```
cp ../*Clone*_quant/*Clone* .
```

All in one place! Now, the code needed to pull out the genes of interest:

```
grep 'Prupe.6G364900.1' *.sf
grep 'Prupe.1G531100.1' *.sf
grep 'Prupe.1G531100.2' *.sf
grep 'Prupe.1G531400.1' *.sf
grep 'Prupe.1G549600.1' *.sf
grep 'Prupe.1G549600.2' *.sf
grep 'Prupe.1G549600.3' *.sf
```

The number we're looking for is in the last column. The results of this can be found in the accompanying excel doc.


# Part 5: The Write-Up

I personally find writing whole sentences in excel docs annoying and making a whole word doc to answer one question seemed silly, so I'm going to do the write-up here! This is the question:

### Analyze the pattern of reads mapped by STAR to single genes vs the reads mapped salmon to transcripts. Are more reads overall being mapped by STAR or Salmon? For the two genes with more than one transcript, is there a dominant transcript across samples?

It seems that generally, more reads overall are being mapped to salmon. For the genes with more than one transcript in salmon, Prupe.1G531100.1 has more reads than Prupe.1G531100.2, while the three forms of Prupe.1G549600 seem to vary as to which transcript has more reads depending on the sample.  


