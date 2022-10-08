# FastQC Analysis

## Preparing files for test 2

Before beginning the FastQC analysis, there's some housekeeping.

First, `cd` into `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2` and then make your test directory: `mkdir <yourusername>`. 

Then, we're going to go into that directory.

`cd <yourusername>`

We're going to make a directory within our personal test directory for our FastQC analysis, and then `cd` into it.

`mkdir 1_fastqc` 

`cd 1_fastqc`

We already have the raw data within the server, so we will need to create a soft link to it. The raw data is located in `/pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2`. We'll use `*.fastq` to move all fastq files at once. The `*` functions as a wild card and will be used in several downstream incidences. If you have issues with this, go through and hit tab + tab after each ../ to get an idea of where you're at. Doing so will display the names of the directories that you can go to. The `.` at the end of the line tells the symbolic link to be created in our 1_fastqc directory.

`ln -s ../../../raw_data/solenopsis_invicta_test2/*.fastq .`
