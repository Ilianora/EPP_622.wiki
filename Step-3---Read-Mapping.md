# Read mapping

In this step, we are going to map our reads back to a genome. 

## Burrows-Wheeler Alignment (BWA)

Make sure that you are in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yoursusername>/`. First, we are going to make a directory for our BWA analysis. 

```
mkdir 3_bwa
cd 3_bwa
```
Since we will be using BWA, I'm going to go ahead and load the necessary packages that we will need for this part of the analysis, which include the BWA and samtools packages. For the samtools package, I'm loading the specific version that we need.

```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```

Next, we're going to symbolically link our reference genome and the indexed reference genome. We'll put this into its own directory. Because this is for class, the genome has already been indexed. Typically, you would have to do it yourself. For your future reference, if you need to reference a genome, you can do as so:
> ```
> # Do not run this for this tutorial! Just an example!
> bwa index <your_organism_reference_genome.fasta>
> ```

Below is the code we need to soft link our reference and indexed genome.

```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```

Now, we're going to link our trimmed files into our `3_bwa` directory. `

```
# Moving out of the Solenopsis genome directory, and back to 3_bwa
cd ../
ln -s ../2_skewer/*trimmed.fastq .
```

We can check that everything moved over using `ls`. Now to explain a little of why we loaded the packages that we did. The BWA package will run the analysis, but its output will be a SAM file. Therefore, we have to open the samtools package. We've already done this above, so we can proceed to using the bwa command, which will output a SAM file that will be converted to a BAM file. If we were to run this on just one sample, it would look like the code below:

```
bwa mem -t 3 \
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
<your_assigned_read_set>-trimmed.fastq \
| samtools view -bSh \
| samtools sort \
-@ 3 -m 4G \
-o <your_assigned_read_set>_sorted.bam 
```

But of course, we want to run it all at once. So we're going to write another for loop. 

```
for b in *trimmed.fastq
do
    BASE=$( basename $b | sed 's/-trimmed.fastq//g')
    echo $BASE

    bwa mem -t 3 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
   $BASE-trimmed.fastq \
    | samtools view -bSh \
    | samtools sort \
    -@ 3 -m 4G \
    -o $BASE
done
```

