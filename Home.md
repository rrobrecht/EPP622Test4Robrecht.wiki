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

