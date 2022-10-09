# Using GATK to Add Read Groups

## GATK

The same as within the course, we are going to follow GATK best practices as described [here.](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels-)

GATK is used to identify short variants (SNPs and Indels) in one or more individuals to produce a joint callset in VCF format. 

Some of this gets kinda repetitive kinda fast, so I've broken it down into further categories to try to make it as clear as possible.

## Preparing to run GATK

Beginning at this step, make sure that you are in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>`. We'll do all of this within our BWA folder, so first we'll `cd` into it. We'll also need to load java v11.0.8 and samtools v1.9.

```
cd 3_bwa/
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9
```

## Using Picard Tools to assign read groups and then index your samples

Picard Tools uses java to add read groups. First, I'll show you the basic code that we could use. However, you know that I won't stand to run it all one by one...

> ```
> java -jar /pickett_shared/software/picard-2.27.4/picard.jar AddOrReplaceReadGroups \
> 	I=<samplename>-sorted.bam \
> 	O=<samplename>-sorted.RG.bam \
> 	RGSM=<samplename> \
> 	RGLB=<samplename> \
> 	RGPL=illumina \
> 	RGPU=<samplename>
> # Now to index the output file
> samtools index <samplename>-sorted.RG.bam
> ```

So here's the for loop we'll use! This will both add read groups and index the files, resulting in .RG.bam and .RG.bam.bai file types.

```
for picto in *-sorted.bam
do
    BASE=$( basename $picto | sed 's/-sorted.bam//g')
    echo $BASE
    
    java -jar /pickett_shared/software/picard-2.27.4/picard.jar AddOrReplaceReadGroups \
	I=$BASE-sorted.bam \
	O=$BASE-sorted.RG.bam \
	RGSM=$BASE \
	RGLB=$BASE \
	RGPL=illumina \
	RGPU=$BASE
    samtools index $BASE-sorted.RG.bam
done
```

In this, we've used the following required arguments: 
> * I = input file (bam or sam)
> * O = output file (bam, sam, or cram)
> * RGSM = read-group sample name
> * RGLB = read-group library
> * RGPL = read-group platform
> * RGPU = read-group platform unit

As always, you can checked that the for loop worked using `ls -lh` or normal `ls` or whichever flags that speak to you.

As a separate note, GATK4 has a combined tool to mark and sort duplicates called MarkDuplicatesSpark tool. This sorts and marks duplicates based on query name and is different from Picard MarkDuplicate tool as it is coordinate sorted. This may be useful for other analyses, but will not be used for our data type.

## Running GATK

First, we're going to `cd` out of our BWA directory and make a new one for our GATK analysis.

```
cd ../
mkdir 4_gatk
cd 4_gatk/
```

Let's prepare the reference for GATK.

```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta
samtools faidx UNIL_Sinv_3.0.fasta
```

This will output our .dict file. Once we have this, we can call SNPs and indels. We're going to run two types of GATK analyses. 




