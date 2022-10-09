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

> ```
> bwa mem -t 3 \
> solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
> <your_assigned_read_set>-trimmed.fastq \
> | samtools view -bSh \
> | samtools sort \
> -@ 3 -m 4G \
> -o <your_assigned_read_set>_sorted.bam 
> ```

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
    -o $BASE-sorted.bam
done
```
Once we get our sorted files, we can use the `samtools flagstat` command to get stats on them. You can do this individually per sample.

> ```
> samtools flagstat <samplename>_-sorted.bam > <samplename>-sorted.stats
> ```

Once again, I'm going to make a for loop to do this more efficiently.

```
for stfs in *-sorted.bam
do
    BASE=$( basename $stfs | sed 's/-sorted.bam//g')
    echo $BASE

    samtools flagstat $BASE-sorted.bam > $BASE-sorted.stats
done
```

Then, we'll get our stats files. We can now use the `cat` command to get some information regarding our samples. You may notice the % of reads mapped, and this value may be very high (>99% reads mapped). However, the percentage is wrong because `bwa` only counts reads that map to the reference as input reads. To rectify this, we're going to use the `bc` command to do some math. If we first `cat` our file, we can get the number of reads mapped (note: not the percentage, but the actual number). We're going to record the number of mapped reads and the supplementary reads from the `cat` information.

> ```
> cat <samplename>_sorted.stats
> ```

But because I think it's a little bit inefficient to `cat` files one by one, I'll use grep to combine the files together. Since it will still contain the name at the front of the code, I can still tell which reads came from where. You could even `scp` this to your Desktop in the case you had a large number of files and try to play with it a different, maybe more efficient way. 

```
grep "" *.stats > stats_files.txt
cat stats_files.txt
```

So now we have our mapped and supplementary reads written down. We want to know how many of these reads actually were mapped, since `bwa` is inaccurate. Now, let's go ahead and do the second part of this - looking at the trimmed samples and doing some math. 

```
spack load bc%gcc@8.4.1
```

> ```
> echo $(cat <samplename>-trimmed.fastq | wc -l)/4 | bc
> ```

Because I also find this inefficient, here's another for loop. This code will print the name of the file and the resulting 'math' done, which gives us the original reads before the mapping. The numbers we get here will function as our denominator. 

```
for trimno in *.fastq
do
    BASE=$( basename $trimno | sed 's/-filtered.fastq//g')
    echo $BASE
    echo $(cat $BASE-trimmed.fastq | wc -l)/4 | bc
done
```

Just to give an example for the future:

> SRR6922141 1,051,910 / 1,068,311 * 100 = 98.47 %

> SRR6922185 1,225,386 / 1,254,903 * 100 = 97.65 %

> SRR6922187 986,550 / 993,372 * 100 = 99.31 %

> SRR6922236 922,747 / 928,913 * 100 = 99.34 %


Importantly, this step indicates that we've kinda done everything right. When the majority of our reads map back, we know that our filtering parameters worked. Thus, I feel comfortable using these data downstream. 

