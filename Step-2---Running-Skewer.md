# Running Skewer

[skewer github](https://github.com/relipmoc/skewer)

Skewer is a fast and accurate adapter trimmer for next-generation sequencing paired-end reads. It has several features such as detecting and removing adapter sequences, trimming sequences based on phred quality scores etc. 

## Preparing to run the data

First, `cd` into `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>`. Then, we're going to make a directory for Skewer.

`mkdir 2_skewer`

`cd 2_skewer`

We're going to soft link the fastq files into this directory.

`ln -s ../../../raw_data/solenopsis_invicta_test2/*.fastq .`

## Run Skewer

Skewer is installed locally on Sphinx, so we don't have to use spack for it. 

Before you run Skewer, think about the data you viewed the html for. Is your data already very high quality? You may be able to filter for a very high quality score. If your data is lower quality, take this into consideration. Below is an example of how to run the command for a single sample.

`/sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 <your subset> -o <outfile name>`

Where the flags used represent:
> * `-t` is the number of threads used
> * `-l` is the minimum length of sequence we want to keep in our analyses 
> * `-Q` is the minimum mean quality score (Phred) score of the sequence across the entire read length

However, we have four samples, and we don't want to waste our time running these all individually. So, we'll use a for loop. A for loop is very helpful for repeating a command. This for loop will essentially look for any file ending in _1.fastq, and then it will remember that anything in front of that is the sample name (BASE). Then, we can tell it using the for loop to run through all samples with the BASE, which will be all the samples we have in our file. 

`for f in *fastq`

`do`

	`BASE=$( basename $f | sed 's/_1.fastq//g')`

	`echo $BASE`


	`/sphinx_local/software/skewer/skewer \`

	`-t 2 -l 95 -Q 30 \`

	`-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \`

	`$f -o $BASE `

`done`






