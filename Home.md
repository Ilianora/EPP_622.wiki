Welcome to the EPP 622 wiki for Test 2! 

This test will cover the following: 
* FastQC analysis
* Trimming
* Read mapping
* Adding read groups
* Variant calling

... in order to identify high quality SNPs and indels against a reference genome.

[Step 1 - FastQC Analysis](https://github.com/Ilianora/EPP_622/wiki/Step-1---FastQC-Analysis)
* In this step, we will take fastq files and run a FastQC analysis on them.

[Step 2 - Running Skewer](https://github.com/Ilianora/EPP_622/wiki/Step-2---Running-Skewer)
* In this step, we will use Skewer to filter and trim samples.
[nolvasan](https://www.google.com/search?q=nolvasan&rlz=1C1GCEU_enUS863US863&oq=nolvasan&aqs=chrome..69i57j0i512l9.1116j1j7&sourceid=chrome&ie=UTF-8)
[[Step 3 - Read Mapping]]
* In this step, we will map reads back to the genome

[[Step 4 - Adding Read Groups]]
* In this step, we will use Picard Tools to add read groups
* Then, we will use GATK to make VCF and GVCFs

[[Step 5 - Variant Filtration]]
* In this step, we will use GATK to combine GVCFs and perform variant filtration