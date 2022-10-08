# Read mapping

In this step, we are going to map our reads back to a genome. 

## Burrows-Wheeler Alignment (BWA)

Make sure that you are in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yoursusername>/`. First, we are going to make a directory for our BWA analysis. 

```
mkdir 3_bwa
cd 3_bwa
```

Next, we're going to symbolically link our reference genome and the indexed reference genome. Because this is for class, the genome has already been indexed. Typically, you would have to do it yourself. For your future reference, if you need to reference a genome, you can do as so:
> ```
> bwa index <yourr_organism_reference_genome.fasta>
> ```