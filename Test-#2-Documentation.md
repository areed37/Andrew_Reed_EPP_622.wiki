# Test #2 Documentation
### FastQC
##### Step 1: Linking files to directory
`ln -s /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq .`
##### Step 2: Running fastqc
`spack load fastqc`
```
for files in *fastq
do
        fastqc $files
done
```
##### Step 3: running multiqc
```
spack load py-multiqc
multiqc .
```
##### Step 4: Skewer to trim data
```
for f in *fastq
do
	BASE=$( basename $f | sed 's/.fastq//g')
	echo $BASE

	/sphinx_local/software/skewer/skewer \
	-t 2 -l 95 -Q 30 \
	-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
	$f -o $BASE 
done
```
##### Step 5: Re-run fastqc on trimmed data
```
for files in *trimmed.fastq
do
        fastqc $files
done
```
### BWA
##### Step 1: link the files
Reference genome:
```
mkdir solenopsis_genome_index
ln -s solenopsis_invicta_genome* solenopsis_genome_index
```
Trimmed fastq files:
`ln -s ../2_skewer/*-trimmed.fastq .`
##### Step 2: Run BWA and samtools flagstat
To make things easy for myself I simply run the flagstat immediately after bwa is done since it runs quickly leaving minimal downtime between bwa runs without adding much code.
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1

for file in *fastq
do
        basename=$(echo "$file" | sed 's/.fastq//')
        bwa mem -t 3 \
        solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \
        $file \
        | samtools view -bSh \
        | samtools sort \
        -@ 3 -m 4G \
        -o ${basename}_sorted.bam

        samtools flagstat ${basename}_sorted.bam > ${basename}_sorted.stats
done
```
Alternatively if I expected flagstat to take a while I might set it up with another for loop once bwa was done. 
Like so:
```
for file in *bam
do
        basename=$(echo "$file" | sed 's/.bam//')
        samtools flagstat $file > ${basename}_sorted.stats
done
```
##### Step 3
