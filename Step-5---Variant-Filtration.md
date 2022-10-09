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

CombineGVCFs wants every individual gvcf listed in a specific way with its own parameter flag. We're going to use a for loop to generate something we can just copy paste. 

```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis/GVCFs/*g.vcf .

echo "/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \\
-R UNIL_Sinv_3.0.fasta \\"

for f in *g.vcf 
do
        echo "-variant $f \\"
done

echo "-O solenopsis_combined.g.vcf.gz"
```

The output of this should be able to be pasted into your terminal again, but just read over it to make sure all the samples you're expecting to be there are actually there. Below is my output from the for loop that I then ran to combine my GVCFs. 

```
/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \
-R UNIL_Sinv_3.0.fasta \
-variant SRR6922148.g.vcf \
-variant SRR6922194.g.vcf \
-variant SRR6922233.g.vcf \
-variant SRR6922241.g.vcf \
-variant SRR6922276.g.vcf \
-variant SRR6922278.g.vcf \
-variant SRR6922291.g.vcf \
-variant SRR6922294.g.vcf \
-variant SRR6922306.g.vcf \
-variant SRR6922308.g.vcf \
-variant SRR6922309.g.vcf \
-variant SRR6922311.g.vcf \
-variant SRR6922314.g.vcf \
-variant SRR6922315.g.vcf \
-variant SRR6922316.g.vcf \
-variant SRR6922318.g.vcf \
-variant SRR6922319.g.vcf \
-variant SRR6922320.g.vcf \
-variant SRR6922321.g.vcf \
-variant SRR6922354.g.vcf \
-variant SRR6922399.g.vcf \
-variant SRR6922446.g.vcf \
-variant SRR6922447.g.vcf \
-variant SRR6922448.g.vcf \
-variant SRR6922449.g.vcf \
-variant SRR6922451.g.vcf \
-variant SRR6922454.g.vcf \
-variant SRR6922470.g.vcf \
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

Typically, you would have a step here that is technically variant quality score recalibration (VQSR). However, that depends on high-quality sets of known variants to use as training. Since we don't have that information, we're going to do some hard threshold filtering.

```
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
```

