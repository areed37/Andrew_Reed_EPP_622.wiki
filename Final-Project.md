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
#SBATCH --mail-type=END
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
```
mkdir bamstats
```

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

```
bash showstats.sh > stat_summary.txt
```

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

### Running cutesv for SVs
##### Step 1: Running cuteSV
```
#!/bin/bash
#SBATCH -J samtools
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

# Create output directory if it doesn't exist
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
##### Step 3: Run stats on each of the vcf files
```
for file in *.vcf
do
        SURVIVOR stats $file -1 -1 -1 ${file}.stats
done
```