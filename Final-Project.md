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
