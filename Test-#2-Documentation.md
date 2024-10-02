# Test #2 Documentation
### FastQC
##### Step 1: Linking files to directory
First set up a directory for the raw data
```
mkdir raw_data
cd raw_data
```
Then link the raw data to that directory
```
ln -s $(readlink -e /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*fastq) .
```
###### Step 1.5: Linking raw data into fastqc folder
Make a fastqc folder and link the raw data to that
```
mkdir 1_fastqc
cd 1_fastqc

ln -s $(readlink -e ../raw_data/*) .
```
##### Step 2: Running fastqc
Load fastqc then run it on every file that ends in fastq
```
spack load fastqc

for file in *fastq
do
        fastqc $file
done
```
###### Step 2.5: running multiqc
>This step is not required but it is good for me to remember

Load multiqc and run it on the current folder
```
spack load py-multiqc
multiqc .
```
### Skewer
##### Step 1: Link the data
Make a new directory for skewer and link the raw data there
```
mkdir 2_skewer
cd 2_skewer

ln -s $(readlink -e ../raw_data/*) .
```
##### Step 2: Run skewer to trim data
For all of the fastq files get the name of the file before the .fastq

run skewer with the same paramaters as used in class

output using the basename of the file

>Skewer is a part of the local software so we do not use spack to load it
```
for file in *fastq
do
	basename=$(echo $file | sed 's/.fastq//')

	/sphinx_local/software/skewer/skewer \
	-t 2 -l 95 -Q 30 \
	-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
	$file -o $basename
done
```
##### Step 3: Re-run fastqc on trimmed data
Now re-run fastqc similarly to how we ran it earlier but this time only on the trimmed.fastq files
```
for files in *trimmed.fastq
do
        fastqc $files
done
```
###### Step 3.5: Running multiqc
>Again, not necessary but good for me to remember.

Loading the multiqc and running it on this file. 
> Note: running multiqc on filtered data can give more information if you include the untrimmed run of fastqc
```
spack load py-multiqc
multiqc .
```
##### Step 4: Count # of sequences in files
There are two ways to do this:

The way it was done in class passed through a for loop (more universal)
```
spack load bc%gcc@8.4.1
for file in *fastq
do
        echo $(cat $file | wc -l)/4 | bc
done
```
Using grep (quicker to write, but you need to check the head for the .fastq files or you could get in trouble [additionally there could be issues if your phred score happens to line up exactly with your sample name]) 
```
grep -c "^@SRR" *fastq
```
### BWA
##### Step 1: link the files
Make a new directory for running bwa

Link the trimmed.fastq files

Make another new directory (within the 3_bwa) and link the reference genome
```
mkdir 3_bwa
cd 3_bwa

ln -s $(readlink -e ../2_skewer/*-trimmed.fastq) .

mkdir solenopsis_genome_index
cd solenopsis_genome_index

ln -s $(readlink -e /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome*) solenopsis_genome_index
cd ..
```
##### Step 2: Run BWA and samtools flagstat
Load bwa then, using a for loop, run an alignment for each of the fastq files

To make things easy for myself I simply run the flagstat immediately after bwa is done.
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
For each of the sorted.stats files print out the filename and what is in the files
```
for files in *sorted.stats
do 
        echo $files
        cat $files
        echo ""
done
```
I do this in a for loop instead of just using `cat *sorted.stats` because this shows me the file name as well as the contents then it gives me a nice space between each file
### GATK Variant Calling
##### Step 1: Adding read groups and indexing with samtools
Load the necessary programs

Using a for loop take all of the sorted bam files and add read groups

Also run samtools for indexing on the bam with read groups that was just created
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
Make a new directory and link the necessary files for gatk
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
Using a for loop call the variants using the same reference genome and settings as we used in class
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
##### Step 3: Counting SNPs
Load bcftools

For all of the vcf files run stats using bcftools then
* show the file name
* display the snps
* display the indels
* put a blank space between files
```
spack load bcftools

for file in *vcf
do
        bcftools stats $file > ${file}.stats.txt
        echo $file
        grep "^SN" ${file}.stats.txt | grep "SNPs"
        grep "^SN" ${file}.stats.txt | grep "indels"
        echo ""
done
```
##### Step 4: Looking at one SNP
Finding only single SNPs

Grab just the header for the table in the vcf file and put that into a text file

Then grab all of the rows of data in the vcf file

Check if both columns 4 (REF) and 5 (ALT) only have 1 character (making it a SNP by deffinition)

Append that list to the snps.txt file
>This could be made into its own vcf file if we just used `grep "^#" SRR6922141_1-trimmed_NC_052664.1.vcf > SRR6922141_1-trimmed_NC_052664_snps.vcf` and changed the file we are appending to accordingly. However I do not need to do that for this test.
```
grep -v "^##" SRR6922141_1-trimmed_NC_052664.1.vcf | head -n 1 > SRR6922141_1-trimmed_NC_052664_snps.txt
grep -v "^#" SRR6922141_1-trimmed_NC_052664.1.vcf \
| awk '{if((length($4)==1)&&(length($5)==1)) print}' \
>> SRR6922141_1-trimmed_NC_052664_snps.txt
```
Using that list I chose the following snp:

| #CHROM | POS | ID | REF | ALT | QUAL | FILTER | INFO | FORMAT | SRR6922141_1-trimmed |
|--------|-----|----|-----|-----|------|--------|------|--------|----------------------|
| NC_052664.1 | 16784 | . | C | G | 166.14 | . | AC=2;AF=1.00;AN=2;DP=4;ExcessHet=0.0000;FS=0.000;MLEAC=2;MLEAF=1.00;MQ=24.00;QD=25.36;SOR=3.258 | GT:AD:DP:GQ:PL | 1/1:0,4:4:12:180,12,0 |

##### Step 5: Looking at one INDEL
Finding only indels

Grab just the header for the table in the vcf file and put that into a text file

Then grab all of the rows of data in the vcf file

Check if columns 4 (REF) or 5 (ALT) have more than 1 character (making it an indel by deffinition)

Append that list to the indels.txt file
```
grep -v "^##" SRR6922141_1-trimmed_NC_052664.1.vcf | head -n 1 > SRR6922141_1-trimmed_NC_052664_indels.txt
grep -v "^#" SRR6922141_1-trimmed_NC_052664.1.vcf \
| awk '{if((length($4)>1)||(length($5)>1)) print}' \
>> SRR6922141_1-trimmed_NC_052664_indels.txt
```
Using that list I chose the following indel:

| #CHROM | POS | ID | REF | ALT | QUAL | FILTER | INFO | FORMAT | SRR6922141_1-trimmed |
|--------|-----|----|-----|-----|------|--------|------|--------|----------------------|
| NC_052664.1 | 892827 | . | TTGA | T | 78.28 | . | AC=2;AF=1.00;AN=2;DP=2;ExcessHet=0.0000;FS=0.000;MLEAC=1;MLEAF=0.500;MQ=60.00;QD=28.08;SOR=2.303 | GT:AD:DP:GQ:PL | 1/1:0,2:2:6:90,6,0 |

> This part is not necessary for the test, but I thought it would be usefull for myself to leave it here.

Using the same strategy as above but putting it into a for loop so we can do all of the vcf files at once

Make text files for each vcf to separate out the snps from the indels using a for loop
* take the basename of the file
* take the table header from the .vcf
* make a file with the header for the single snps
* grab all of the snps from the .vcf
* look for ones that only have single snps
* append those to the header file
```
for file in *1.vcf
do
        basename=$(echo "$file" | sed 's/.1.vcf//')

        header=$(grep -v "^##" $file | head -n 1)

        $header > ${basename}_snps.txt
        grep -v "^#" $file \
        | awk '{if((length($4)==1)&&(length($5)==1)) print}' \
        >> ${basename}_snps.txt

        $header > ${basename}_indels.txt
        grep -v "^#" $file \
        | awk '{if((length($4)>1)||(length($5)>1)) print}' \
        >> ${basename}_indels.txt
done
```

##### Step 6: Viewing SNP on IGV
Making a new directory for the files I wanted to send to IGV

Then soft linking all of the files I want to include
```
mkdir 5_IGV
cd 5_IGV

ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa .
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.fai .
ln -s ../4_gatk/SRR6922141*vcf .
ln -s ../4_gatk/SRR6922141*bam .
ln -s ../4_gatk/SRR6922141*bai .
```

Tarballing the files
>Here I use * because I moved the files I wanted into a separate directory
```
tar -hczf igv_files.tar.gz *
readlink -e ./igv_files.tar.gz
```

Opening new terminal on computer and downloading the zip file
```
scp areed37@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/areed37/5_IGV/igv_files.tar.gz .
```
### Extra Credit 2: Joint Genotyping
##### Step 1: Running genomic vcf
Using the for loop that was given to us in lab
```
# for each of the sorted bam files
for file in *sorted.RG.bam
do
        # get the name of the file
        basename=$(echo "$file" | sed 's/_sorted.RG.bam//')

        # run gatk on each file
        /pickett_shared/software/gatk-4.2.6.1/gatk \
                --java-options "-Xmx4G" \
                HaplotypeCaller \
                -R solenopsis_invicta_genome.fa.gz \
                -I $file \
                -O ${basename}.g.vcf \
                -ERC GVCF
done
```
##### Step 2: Combining genomic vcfs
Make a new directory for combining vcfs

Link the files I need
```
# make a new directory for combining the vcfs
mkdir 6_gatk_combine
cd 6_gatk_combine

# link the reference genome
ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) .
# link the genomic vcf files
ln -s $(readlink -e ../4_gatk/*g.vcf) .
```

Actually run the command to combine the genomic vcf files

```
# create the sample list
ls *.g.vcf > sample.list

# run CombineGVCFs
/pickett_shared/software/gatk-4.2.6.1/gatk \
	CombineGVCFs \
	-R solenopsis_invicta_genome.fa.gz \
	--variant sample.list \
	-O solenopsis_combined.g.vcf.gz
```
##### Step 3: Genotyping GVCFs
Use gatk to genotype the genomic vcf files
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	--java-options "-Xmx10g" \
	GenotypeGVCFs \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf.gz \
	-O solenopsis_combined.vcf.gz
```
Check snps
```
spack load bcftools

bcftools stats solenopsis_combined.vcf.gz > solenopsis_combined.vcf.stats.txt

less solenopsis_combined.vcf.stats.txt
```
##### Step 4: Hard filtering
Make a new directory for filtering the the genomic vcfs

Link the genome and combined vcf files
```
mkdir 7_filter
cd 7_filter

ln -s $(readlink -e ../6_gatk_combine/solenopsis_invicta_genome*) .
ln -s $(readlink -e ../6_gatk_combine/solenopsis_combined.vcf*) .
```

Use gatk to run the filtering using the same parameters we used in class

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	VariantFiltration \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.vcf.gz \
	-O solenopsis_combined.GATKfilters.vcf \
	--filter-name "QD_filter" --filter-expression "QD < 2.0" \
	--filter-name "FS_filter" --filter-expression "FS > 60.0" \
	--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
	--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
	--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
	--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"

bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf > solenopsis_combined.GATKfilters.vcf.stats.txt
```
##### Step 5: Counting SNPs and indels
Just using grep to pull up the total number of SNPs and indels
```
grep 'number of SNPs:' *stats.txt
grep 'number of indels:' *stats.txt
```