# Test #2 Documentation
### FastQC
##### Step 1: Linking files to directory
```
mkdir raw_data
cd raw_data
ln -s $(readlink -e /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq) .
```
###### Step 1.5: Linking raw data into fastqc folder
```
mkdir 1_fastqc
cd 1_fastqc

ln -s $(readlink -e ../raw_data/*) .
```
##### Step 2: Running fastqc
```
spack load fastqc

for files in *fastq
do
        fastqc $files
done
```
###### Step 2.5: running multiqc
```
spack load py-multiqc
multiqc .
```
### Skewer
##### Step 1: Link the data
```
mkdir 2_skewer
cd 2_skewer

ln -s $(readlink -e ../raw_data/*) .
```
##### Step 2: Run skewer to trim data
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
##### Step 3: Re-run fastqc on trimmed data
```
for files in *trimmed.fastq
do
        fastqc $files
done
```
###### Step 3.5: Running multiqc
```
spack load py-multiqc
multiqc .
```
### BWA
##### Step 1: link the files
Reference genome:
```
mkdir solenopsis_genome_index
ln -s $(readlink -e /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome*) solenopsis_genome_index
```
Trimmed fastq files:
```
ln -s $(readlink -e ../2_skewer/*-trimmed.fastq) .
```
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
##### Step 3: Looking at the sorted.stats results
```
for files in *sorted.stats
do 
        echo $files
        cat $files
done
```
### GATK Variant Calling
##### Step 1: Adding read groups and indexing with samtools
```
spack load openjdk@11.0.8_10
spack load samtools@1.15.1

for file in *sorted.bam
do
        basename=$(echo "$file" | sed 's/_sorted.bam//')
        /pickett_shared/software/gatk-4.2.6.1/gatk \
                AddOrReplaceReadGroups \
                --INPUT $file \
                --OUTPUT ${basename}_sorted.RG.bam \
                --RGSM $basename \
                --RGLB $basename \
                --RGPL ILLUMINA \
                --RGPU $basename

        samtools index ${basename}_sorted.RG.bam
done
```
###### Step 1.5: Linking necessary files
```
mkdir 4_gatk
cd 4_gatk

# link the sorted RG BAM and its index
ln -s $(readlink -e ../3_bwa/*_sorted.RG.*) ./

# link some relevant reference genome files
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz . # The compressed reference file
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi . # The bgzip index for the reference
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . # The genome index from samtools faidx
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . # The sequence dictionary from CreateSequenceDictionary

```
##### Step 2: Calling variants with GATK
```
for file in *sorted.RG.bam
do
        basename=$(echo "$file" | sed 's/_sorted.RG.bam//')

        /pickett_shared/software/gatk-4.2.6.1/gatk \
                --java-options "-Xmx4G" \
                HaplotypeCaller \
                -R solenopsis_invicta_genome.fa.gz \
                -I $file \
                -O ${basename}_NC_052664.1.vcf \
                -bamout ${basename}_sorted_NC_052664.1.RG.realigned.bam \
                -L NC_052664.1
done
```
##### Step 3: Looking at one SNP
| #CHROM | POS | ID | REF | ALT | QUAL | FILTER | INFO | FORMAT | SRR6922141_1-trimmed |
|--------|-----|----|-----|-----|------|--------|------|--------|----------------------|
| NC_052664.1 | 16784 | . | C | G | 166.14 | . | AC=2;AF=1.00;AN=2;DP=4;ExcessHet=0.0000;FS=0.000;MLEAC=2;MLEAF=1.00;MQ=24.00;QD=25.36;SOR=3.258 | GT:AD:DP:GQ:PL | 1/1:0,4:4:12:180,12,0 |

##### Step 4: Looking at one INDEL
| #CHROM | POS | ID | REF | ALT | QUAL | FILTER | INFO | FORMAT | SRR6922141_1-trimmed |
|--------|-----|----|-----|-----|------|--------|------|--------|----------------------|
| NC_052664.1 | 892827 | . | TTGA | T | 78.28 | . | AC=2;AF=1.00;AN=2;DP=2;ExcessHet=0.0000;FS=0.000;MLEAC=1;MLEAF=0.500;MQ=60.00;QD=28.08;SOR=2.303 | GT:AD:DP:GQ:PL | 1/1:0,2:2:6:90,6,0 |



