# Using GATK to Add Read Groups

## GATK

The same as within the course, we are going to follow GATK best practices as described [here.](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels-)

GATK is used to identify short variants (SNPs and Indels) in one or more individuals to produce a joint callset in VCF format. 

## Preparing to run GATK

Beginning at this step, make sure that you are in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>`. We'll do all of this within our BWA folder, so first we'll `cd` into it. We'll also need to load java v11.0.8 and samtools v1.9.

```
cd 3_bwa/
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9
```

## Using Picard Tools to assign read groups.

Picard Tools uses java to add read groups. First, I'll show you the basic code that we could use. However, you know that I won't stand to run it all one by one...

> ```
> java -jar /pickett_shared/software/picard-2.27.4/picard.jar AddOrReplaceReadGroups \
> 	I=<your_read_set>_sorted.bam \
> 	O=<your_read_set>_sorted.RG.bam \
> 	RGSM=<your_read_set> \
> 	RGLB=<your_read_set> \
> 	RGPL=illumina \
> 	RGPU=<your_read_set>
> ```

So here's the for loop we'll use!

```

```


