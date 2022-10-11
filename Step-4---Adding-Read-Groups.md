# Using GATK to Call SNPs/Indels

## GATK

The same as within the course, we are going to follow GATK best practices as described [here.](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels-)

GATK is used to identify short variants (SNPs and Indels) in one or more individuals to produce a joint callset in VCF format. Throughout this tutorial, we use v4.2.6.1.

Some of this gets kinda repetitive kinda fast, so I've broken it down into further categories to try to make it as clear as possible.

## Preparing to run GATK

Beginning at this step, make sure that you are in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>`. We'll do all of this within our BWA folder, so first we'll `cd` into it. We'll also need to load java v11.0.8 and samtools v1.9.

```
cd 3_bwa/
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9
```

## Using Picard Tools to assign read groups and then index your samples

Picard Tools uses java to add read groups. In the name, we can see we're using v2.27.4. First, I'll show you the basic code that we could use. However, you know that I won't stand to run it all one by one...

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

Once we do that, we have to soft link our files again - we want to include our BAM files with read groups, the indexed BAM files with read groups (ending in .bai), and the reference genome.

```
ln -s ../3_bwa/*-sorted.RG.bam .

ln -s ../3_bwa/*-sorted.RG.bam.bai .

ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta
```

Let's prepare the reference for GATK.

```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta
samtools faidx UNIL_Sinv_3.0.fasta
```

This will output our .dict file. Once we have this, we can call SNPs and indels. We're going to run two types of GATK analyses. 

The first one will output a .vcf file. This file will have called variants. The below code is if you were to run it on a singular sample.

> ```
> /pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
>         -R UNIL_Sinv_3.0.fasta \
>         -I <your_read_set>_sorted.RG.bam \
>         -O <your_read_set>.vcf
> ```

Here's the for loop we'll use to run it across all the files.

```
for vcf in *-sorted.RG.bam
do
 BASE=$( basename $vcf | sed 's/-sorted.RG.bam//g')
echo $BASE

/pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
    -R UNIL_Sinv_3.0.fasta \
    -I $BASE-sorted.RG.bam \
    -O $BASE.vcf

done
```

Once this is complete, we should have a .vcf file for every sample. This file will contain the called SNPs and indels. We can get a glimpse of what's in this by doing the following:

```
tail <samplename>.vcf
```

Which will show us the last few lines of one of the samples. 

Now, we want to get information on these SNPs and indels that aren't wildly overwhelming. We're going to use `bcftools` to get stats on our files.

```
spack load bcftools
```

We can run it on a singular sample as described below...

> ```
> bcftools stats <samplename>.vcf > <samplename>.vcf.stats.txt
> ```

...but here's another for loop to do it for you. 

```
for bcfstats in *.vcf
do
    BASE=$( basename $bcfstats | sed 's/.vcf//g')
    echo $BASE

    bcftools stats $BASE.vcf > $BASE-vcf_stats.txt
done
```

Once we get all of these individual stats files, I'm going to pull out the stats info I want from them. Then, I'm going to examine the resultant .txt file in nano to pull out the number of SNPs and indels per sample.

```
grep "" *-vcf_stats.txt > stats_files.txt
spack load nano
nano stats_files.txt
```

## Run GATK to get a .g.vcf

While we have the .vcf, we are also going to call SNPs and indels using GVCF mode. This will keep a record of every gene whether or not a variant was called at the position. While this makes these files bigger and ... clunkier, we can get some really useful information from it. From this code, we'll also be able to see realigned reads. 

```
for gvcf in *-sorted.RG.bam
do
        BASE=$( basename $gvcf | sed 's/-sorted.RG.bam*//g' )
        echo $BASE

        /pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I $BASE-sorted.RG.bam \
        -O $BASE.g.vcf \
        -ERC GVCF \
        -bamout $BASE-sorted.RG.realigned.bam

done
```

Now we'll have our realigned reads as well. Now that we have them, what do we do with them? We want to know the SNPs that were called. We can visualize these data a few ways. The file will be pretty big. The following examples will just be for one sample.

```
tail SRR6922141.g.vcf
```

When we visualize this, I see a lot of <NON_REF> columns. This is likely not a real SNP. But we can use nano/vim/whatever your preferred device is to dig through the data some more.

```
spack load nano
```

I'm going to use nano to visualize one of my .vcf files.

```
nano SRR6922141.vcf
```

Once you're in the file, you can scroll down to see all the information. There's definitely a lot of information there. You can use CTRL + w to search, and CTRL + v to page down past the header information. 

## Running IGV

[IGV Software](https://software.broadinstitute.org/software/igv/)

Once we have our .vcf files, we can use IGV to visualize where our variants are in relation to the reference genome. We're going to `scp` the following files to our Desktop (so, open a new terminal):
* reference genome
* indexed reference genome (.fai)
* the reads that have been sorted and read groups have been added (-sorted.RG.bam)
* the reads that have been sorted, read groups added, and indexed (-sorted.RG.bam.bai)
* the reads that have been sorted, read groups added, and realigned (-sorted.RG.realigned.bam)
* the reads that have been sorted, read groups added, realigned, and indexed (-sorted.RG.realigned.bam.bai)

Once you scp these onto your desktop, we can then open IGV to put the information in. IGV is used to visualize and interact with genomic data.  The benefit of IGV is we can tell if the SNPs in our vcf file are supported by what we can visualize in IGV. Then, we can also find examples of read realignment by GATK. 

### Loading a genome sequence

To load a new genome into IGV, go to _Genomes > Load Genome from File_ and select your genome. From this point, IGV will remember this genome for future research.

### Loading your BAM file and genome annotation

Now to look at our sample, we can go to _File > Load from File_ and select one or more BAM files to load into IGV. Once you upload your BAM file, you can zoom in to visualize where SNPs are located. 



