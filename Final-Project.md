# Final Project Documentation
### FastQC
##### Step 1: Unziping files to directory
First set up a directory for the raw data
```
mkdir raw_data
cd raw_data
```
I need to copy the compressed files because I can not run them as they are, and I need write permissions to unzip them
```
cp /pickett_sphinx/projects/areed37_dogwoodSVS/raw_data/* . 
```
Now I can unzip the files
```
gunzip *
```
###### Step 2: Running fastqc
Make a fastqc folder and link the raw data to that
```
mkdir 1_fastqc
cd 1_fastqc

ln -s ../raw_data/*fastq .
```
Load fastqc then run it on every file that ends in fastq
```
spack load fastqc

for file in *fastq
do
        fastqc $file
done
```
###### Step 2.5: running multiqc
Load multiqc and run it on the current folder to compile all of the qc reports into one.
```
spack load py-multiqc
multiqc .
```
The data looks good from this output so I am continuing without using skewer.
### bbmap to check the stats
