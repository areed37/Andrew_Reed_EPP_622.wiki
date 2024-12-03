# Final Project Documentation
### FastQC
###### Step 1: Running fastqc
Make a fastqc folder and link the raw data to that
```
mkdir 1_fastqc
cd 1_fastqc

ln -s ../../raw_data/*fastq.gz .
```
Load fastqc then run it on every file that ends in fastq
```
spack load fastqc

for file in *fastq
do
        fastqc $file
done
```
###### Step 1.5: running multiqc
Load multiqc and run it on the current folder to compile all of the qc reports into one.
```
spack load py-multiqc
multiqc .
```
The data looks good from this output so I am continuing without using skewer.
### Preparing the reference genome
##### Step 1: Runnign bbmap to check the stats
```
file=CherBrave_3.0.0_Hap2_final.Chr.fasta
basename=$(echo "$file" | sed 's/.fasta//')

/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=$file \
> ${basename}.stats.txt
```
##### Step 2: Running minimap2 to index the reference genome
```
minimap2 -t 6 -d CherBrave_3.0.0_Hap2_final.Chr.mmi CherBrave_3.0.0_Hap2_final.Chr.fasta
```
## Switch over to ISAAC
### Running alingnments
> Note: I tested how long the alignment would take first on a few of the smaller files before running the code. Since it took less than an hour with 48 cores I just ran everything on the short queue

##### Step 1: Running minimap2 for alignments
Setup conda environment
```
conda create -n minimap2 bioconda::minimap2
conda activate minimap2
```
Send the script to run on ISAAC
* Setup for the script to email me when it is done running
* send as an array so things can potentially get done in parallel
* use 48 cores for each alignment to get it done quickly and set it to run for the max time on the short queue just in case it takes longer than expected.
* Hook our environment and current space to write the outputs easily.
* Activate the conda environment (just in case)
* load samtools so our output is automatically converted to bam and we do not need to worry about using the sam files
* Instead of making a file listing the files to use I just use ls to put out all of the fasta.gz files to run and pipe that into sed like normal
* use 47 threads with minimap2 (one less than the cores requested)
* pipe that directly into samtools to get a bam file
* Immediately run the stats
* Also do indexing
<minimap2.qsh>
```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --array=1-12
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
module load samtools

infile=$(ls *.fastq.gz | sed -n -e "${SLURM_ARRAY_TASK_ID} p")
outfile=$(basename $infile | sed 's/.fastq.gz//')

minimap2 -ax map-hifi \
 -t 47 \
 --eqx \
 CherBrave_3.0.0_Hap2_final.Chr.mmi \
 $infile \
 | samtools sort -@ 6 -m 4G \
 -o ${outfile}_sorted.bam

samtools flagstat ${outfile}_sorted.bam > ${outfile}_sorted.stats
samtools index -@ 6 ${outfile}_sorted.bam
```
##### Step 1.5 Running samtools
All of the samtools are very quick and easy to run so I just did all of it in the previous part
```
 | samtools sort -@ 6 -m 4G \
 -o ${outfile}_sorted.bam
samtools flagstat ${outfile}_sorted.bam > ${outfile}_sorted.stats
samtools index -@ 6 ${outfile}_sorted.bam
```
### Running qualimap to look at coverage
##### Step 1: running qualimap
Make a directory to hold all of the bamstats
```
mkdir bamstats
```
Setup the conda environment
```
conda create -n qualimap bioconda::qualimap
conda activate qualimap
```
Send the script to run on ISAAC
* Use only 16 cores since this is less computationally intensive
* Setup arrays again
* This time list out the bam files
* have it make a new directory within the bamstats folder for each of the bam files (done automatically when calling qualimap)
<qualimap.qsh>
```
#!/bin/bash
#SBATCH -J qualimap
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --array=1-12
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate qualimap

infile=$(ls *.bam | sed -n -e "${SLURM_ARRAY_TASK_ID} p")
outfile=$(basename $infile | sed 's/.bam//')

qualimap bamqc -bam $infile -outdir bamstats/$outfile -nt 15 --java-mem-size=32G
```
##### Step 2: Condense all of the stats into one file
move to the bamstats folder
```
cd bamstats
```
Script for showing the stats from each of the directories in the bamstats folder
* Look at all of the folders 
* Print the folder name
* Look at the genome results 
* * grab the number of reads
* * grab the number of mapped reads
* * grab the coverage data and filter out the lines that have '>=' in it
<showstats.sh>
```
for folder in $(ls -d */)
do
        echo $folder
        cat ${folder}genome_results.txt | grep "number of reads"
        cat ${folder}genome_results.txt | grep "number of mapped reads"
        cat ${folder}genome_results.txt | grep "coverage" | grep -v ">="
done
```
take the output of showstats.sh and write it to a text file
```
bash showstats.sh > stat_summary.txt
```
### Running cutesv for SVs
##### Step 1: Running cuteSV
Setup the conda environment
```
conda create -n cutesv bioconda::cutesv
conda activate cutesv
```
Send the script to run on ISAAC
* CuteSV is quick so it only needs 30 minutes and 11 cores
* We make temporary output directories for each file since if they all used the same output directory they would write over eachother's information
* all other parameters are just from class
<cutesv.qsh>
```
#!/bin/bash
#SBATCH -J cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --array=1-12
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate cutesv

infile=$(ls *.bam | sed -n -e "${SLURM_ARRAY_TASK_ID} p")
outfile=$( basename $infile | sed 's/.bam//' )

# Create output directory incase it doesn't exist
mkdir -p ${outfile}_cuteSV_tmp

cuteSV \
 --max_cluster_bias_INS 1000 \
 --diff_ratio_merging_INS 0.9 \
 --max_cluster_bias_DEL 1000 \
 --diff_ratio_merging_DEL 0.5 \
 --threads 10 \
 --genotype \
 $infile \
 CherBrave_3.0.0_Hap2_final.Chr.fasta \
 ${outfile}.gt.vcf \
 ./${outfile}_cuteSV_tmp
```
##### Step 2: combine the .vcf files for each species
Setup the conda environment
```
conda create -n survivor bioconda::survivor
conda activate survivor
```
This would be more difficult to setup as an array so I just used for loops (also it is very fast so we do not gain much by using an array)
* only using 4 cores because it is so fast
* The accessions all have filenames that list the specific type of plant used before the first underscore, so I take advantage of that here to make a list of the unique headers (called species).
* using that list we can make a for loop so for each value in the "species" list we grab every file that has the same header and write that to a file so SURVIVOR can use it
* Then SURVIVOR writes out the new vcf file. I just used the basic settings on the SURVIVOR github page.
<combine_vcf.qsh>
```
#!/bin/bash
#SBATCH -J combine_vcf
#SBATCH --nodes=1
#SBATCH --cpus-per-task=4
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=areed37@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate survivor

# list out the vcf files cut out the first line before the underscore and only use unique values
species=$(ls *.vcf | cut -d '_' -f1 | uniq)

for group in $species
do
        echo $group
        ls ${group}*.vcf > ${group}.files
        SURVIVOR merge ${group}.files 1000 2 1 1 0 30 ${group}_merged.vcf
done

for file in *.vcf
do
        SURVIVOR stats $file -1 -1 -1 ${file}.stats
done
```
##### Step 2.5: Run stats on each of the vcf files
> This is very simple to run so I ran it with the previous loop
```
for file in *.vcf
do
        SURVIVOR stats $file -1 -1 -1 ${file}.stats
done
```