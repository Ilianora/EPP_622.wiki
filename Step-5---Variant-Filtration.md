# Variant filtration

To perform variant filtration, we will have to first combine our GVCFs. Then, we will recall all the variants and look at our SNPs. At this step, the SNPs we call will be unfiltered, so we will filter the variants we called. Filtering them will allow for us to reduce our false positives. At the end of this, we will have a list of only variants that passed our filtering criteria. 

## Preparing to run samples

We're starting at `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>/`. 

```
mkdir 5_gatk_combine
cd 5_gatk combine
```