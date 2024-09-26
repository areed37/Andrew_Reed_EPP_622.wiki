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