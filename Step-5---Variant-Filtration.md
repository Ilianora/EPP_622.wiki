# Variant filtration

To perform variant filtration, we will have to first combine our GVCFs. Then, we will recall all the variants and look at our SNPs. At this step, the SNPs we call will be unfiltered, so we will filter the variants we called. Filtering them will allow for us to reduce our false positives. At the end of this, we will have a list of only variants that passed our filtering criteria. 

## Preparing to run samples

We're starting at `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>/`. Make a directory for your combined GATK analysis.

```
mkdir 5_gatk_combine
cd 5_gatk combine
```

Then, we're going to link over the reference files that we need.

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta

ln -s ../4_gatk/UNIL_Sinv_3.0.fasta.fai

ln -s ../4_gatk/UNIL_Sinv_3.0.dict .
```

Now, we're going to link over all of our files so that the GATK CombineGVCFs command knows what to combine. We are going to use CombineGVCFs, but if you have a very large study, you should consider GenomicsDBImport.

CombineGVCFs wants every individual gvcf listed in a specific way with its own parameter flag. We're going to use a for loop to generate something we can just copy paste. In order to do this, we need to spack load our packages as well.

```
ln -s ../4_gatk/*g.vcf .

spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9

echo "/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \\
-R UNIL_Sinv_3.0.fasta \\"

for comb in *g.vcf 
do
        echo "-variant $comb \\"
done
```

The output of this should be able to be pasted into your terminal again, but just read over it to make sure all the samples you're expecting to be there are actually there. Below is my output from the for loop that I then ran to combine my GVCFs. 

```
/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \
-R UNIL_Sinv_3.0.fasta \
-variant SRR6922141.g.vcf \
-variant SRR6922185.g.vcf \
-variant SRR6922187.g.vcf \
-variant SRR6922236.g.vcf \
-O solenopsis_combined.g.vcf.gz
```

Now we have our combined GVCFs file (named solenopsis_combined.g.vcf.gz). We're going to call the variants on our combined GVCFs.

```
/pickett_shared/software/gatk-4.2.6.1/gatk --java-options "-Xmx10g" GenotypeGVCFs \
   -R UNIL_Sinv_3.0.fasta  \
   -V solenopsis_combined.g.vcf.gz \
   -O solenopsis_combined.vcf.gz
```

We can then inspect how many SNPs we have. While we get answers from this, consider that they are unfiltered and we'll have a lot of false positives at this step. 

```
spack load bcftools
bcftools stats solenopsis_combined.vcf.gz > solenopsis_combined.vcf.stats.txt
```

Typically, you would have a step here that is technically variant quality score recalibration (VQSR). However, that depends on high-quality sets of known variants to use as training. Since we don't have that information, we're going to do some hard threshold filtering. We'll also need to unzip our `solenopsis_combined.vcf` file.

```
gunzip solenopsis_combined.vcf.gz
```

```
# Just an example of a 'basic filter' - you don't need to run this
/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V solenopsis_combined.vcf \
        -O solenopsis_combined.Basicfilters.vcf.gz \
        -filter-name "basic_filter" -filter "QUAL > 20.0 && DP > 5"

# Variant filtration per GATK recommendations - you should run this
/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V solenopsis_combined.vcf \
        -O solenopsis_combined.GATKfilters.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum" -filter "ReadPosRankSum < -8.0" 
```

In the above code, the arguments that we include for filtering are:
> * QD = QualByDepth
> * FS = FisherStrand - filter for strand bias
> * SOR = StrandOddsRatio
> * MQ = RMSMappingQuality
> * MQRankSum = MappingQualityRankSumTest
> * ReadPosRankSum

Out of this, we get the filtered files. We see both samples that passed and failed checks. So now, we're going to filter our data to only get the variants that passed using bcftools. 

```
bcftools stats -f "PASS,." solenopsis_combined.vcf.gz >solenopsis_combined.vcf.stats.txt

bcftools stats -f "PASS,." solenopsis_combined.Basicfilters.vcf.gz >solenopsis_combined.Basicfilters.vcf.stats.txt

bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf.gz >solenopsis_combined.GATKfilters.vcf.stats.txt
grep 'number of SNPs:' *stats.txt
grep 'number of indels:' *stats.txt
```
Number of SNPs

> solenopsis_combined.Basicfilters.vcf.stats.txt:SN       0 number of SNPs:       3194
>
> solenopsis_combined.GATKfilters.vcf.stats.txt:SN 0      number of SNPs: 36851
>
> solenopsis_combined.vcf.stats.txt:SN 0  number of SNPs: 52557

Number of indels

> solenopsis_combined.Basicfilters.vcf.stats.txt:SN       0 number of indels:     333
>
> solenopsis_combined.GATKfilters.vcf.stats.txt:SN 0      number of indels:       5130
>
> solenopsis_combined.vcf.stats.txt:SN 0  number of indels: 7442