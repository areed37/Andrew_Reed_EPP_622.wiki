# Test 3 Documentation
## Part 1: Option 1. I want to learn about nanopore and/or practice assembly.
### Input read #
Counting the number of input reads with grep
```
grep -c "^@" microcitrus_australasica_nanopore.4.fastq
```
### FastQC
##### Step 1: linking files to directory
First set up a directory for the raw data
```
mkdir raw_data
cd raw_data
```
Then link the raw data to that directory
```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```
###### Step 1.5: linking raw data into fastqc folder
Make a fastqc folder and link the raw data to that
```
mkdir 1_fastqc
cd 1_fastqc

ln -s $(readlink -e ../raw_data/*) .
```
##### Step 2: running fastqc
Make a file with the names of all of the fastq files
```
ls *fastq > files.txt
```
Setup an environment to run fastqc
```
conda create -n fastqc bioconda::fastqc
```
Setup a file to run the fastqc (we do not need an array because it is just one fastq file)
<run_fastqc.qsh>
```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=3
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate fastqc
infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" files.txt)
fastqc -t 3 $infile
```
### Flye
##### Step 1: setup
Make a folder to run flye in
```
mkdir 2_flye
cd 2_flye
```
Link the fasta file
```
ln -s $(readlink -e ../raw_data/*) .
```
##### Step 2: running Flye
Make a conda environment for running flye
```
conda create -n flye bioconda::flye
```
Run flye script

> Note: Flye needs an approximate genome size I just googled it and got ~311mb so I set it to 315m it said the coverage was low (around 4x) so maybe we are just dealing with one chromosome? 

<flye.qsh>
```
#!/bin/bash
#SBATCH -J flye
#SBATCH -N 1
#SBATCH -c 48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate flye

flye --nano-raw microcitrus_australasica_nanopore.4.fastq \
     -g 315m \
     -o microcitrus_australasica_nanopore.4.flye \
     -t 48
```
### Bbmap
##### Step 1: setup
make a new folder for bbmap
```
mkdir 3_bbmap
cd 3_bbmap
```
Link in the assembly fasta file
```
ln -s ../2_flye/microcitrus_australasica_nanopore.4.flye/assembly.fasta
```
##### Step 2: running bbmap
Make a conda environment for running bbmap
```
conda create -n bbmap bioconda::bbmap
```
Run the bbmap script
```
bash bbmap.sh
```
<bbmap.sh>
```
conda activate bbmap

stats.sh -Xmx10g \
 in=assembly.fasta \
 > assembly.stats.txt
```
### Compleasm
##### Step 1: setup
make a new folder for compleasm
```
mkdir 4_compleasm
cd 4_compleasm
```
Link in the assembly fasta file
```
ln -s ../2_flye/microcitrus_australasica_nanopore.4.flye/assembly.fasta
```
##### Step 2: run compleasm
make conda environment for compleasm
```
conda create -n compleasm bioconda::compleasm
```
Run the script for compleasm
```
sbatch compleasm.qsh
```
We use viridiplantae here because our assembly is from a plant genome
<compleasm.qsh>
```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm

compleasm download viridiplantae
compleasm \
 run \
 -a assembly.fasta \
 -o assembly.compleasm \
 -t 10 \
 -l viridiplantae
```
## Part 2: Option 2. I want to learn about structural variants and/or vcf files.
### Sniffles
##### Step 1: link in results from the lab
Link in the minimap2 results to run sniffles, and the cutesv for comparison
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/areed37/2_minimap2/ 1_minimap2
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/analysis/areed37/3_cutesv/
```
##### Step 2: Running sniffles
Set up a script and run sniffles
```
sbatch sniffles.qsh
```
<sniffles.qsh>
```
#!/bin/bash
#SBATCH -J sniffles
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate sniffles

sniffles \
 -i CherBrave_Run1.bam \
 -v CherBrave_Run1.sniffles.vcf \
 --reference AppSpring_1.0.0_Hap1.Chr11.fasta
```