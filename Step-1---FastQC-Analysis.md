# FastQC Analysis

## Preparing files for test 2

Before beginning the FastQC analysis, there's some housekeeping.

First, `cd` into `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2` and then make your test directory: `mkdir <yourusername>`. 

Then, we're going to go into that directory.

```
cd <yourusername>
```

We're going to make a directory within our personal test directory for our FastQC analysis, and then `cd` into it.

```
mkdir 1_fastqc
``` 

```
cd 1_fastqc
```

We already have the raw data within the server, so we will need to create a soft link to it. The raw data is located in `/pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2`. We'll use `*.fastq` to move all fastq files at once. The `*` functions as a wild card and will be used in several downstream incidences. If you have issues with this, go through and hit tab + tab after each ../ to get an idea of where you're at. Doing so will display the names of the directories that you can go to. The `.` at the end of the line tells the symbolic link to be created in our 1_fastqc directory.

```
ln -s ../../../raw_data/solenopsis_invicta_test2/*.fastq .
```

This should deposit 4 fastq files into your 1_fastqc directory. You can check this by using `ls`.

## Running FastQC

In order to run FastQC, we will first have the load it through spack. Additionally, we will also make note of the version we're using. Since packages can update and functionality can change, it's always important to report your package version. We will use the `fastqc -v` to record our version number.

```
spack load fastqc
fastqc -v
```

Now that the package is loaded, and we know that we're using FastQC v0.11.9,  we can view the help information to decide what arguments we will need for our filtering. You can do this using `fastqc -h`. 

Knowing our options, we're going to run the function. Once again, we're going to use the wildcard to let it know we want to run FastQC on all the files.

```
fastqc *.fastq
```

You should immediately see progress bars as it completes samples. Once the samples are complete, you will find .zip and .html files in your 1_fastqc directory. We're going to copy them to our desktop so that we can see the .html files. Open a terminal window on your personal computer and do the following:

We're first going to `cd` to our Desktop so that we can click on the files once we get them out. You can technically put the files anywhere, so you can change this to wherever you'd prefer the files to go. 

```
cd Desktop
``` 

We're now going to `scp`, or secure copy, our .html files from Sphinx servers to our Desktop. You will need to know the path on the Sphinx servers to your .html files. The easiest way to get this is typing `pwd`, or the path to your working directory, while in your directory in Sphinx that contains the .html files. Keep in mind that this is how you `scp` several html files at once.

```
scp '<yourusername>@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/<yourusername>/1_fastqc/*html' ./
```

You will see a progress bar for every sample. Now, open the .html files on your desktop to inspect your samples. For the test, take a screenshot of the top of one of the samples to show that you opened it on your desktop.

## Assessing the FastQC files

Once I open these, I look for how many sequences and the sequence length. These sequences look pretty high quality already, so we know we can ask these files to be pretty high quality downstream. Paying attention at this step will allow you to be able to determine your parameters for filtering and trimming in the next step.
