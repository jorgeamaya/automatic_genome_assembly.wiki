# Migrating the pipeline to a different system

I designed these scripts to run on the HPCC of the University of Groningen, which uses SLURM Version 16.05. Review [the program architecture](pipeline_architecture.mkd) before doing editing the scripts. Although I can't provide specific advice on how to adapt the pipeline to a different system, here is a list of the most likely problems:

## General guidance

1. <a href="#resources">Requesting resources</a>
1. <a href="#jobs">Subordinate jobs</a>
1. <a href="#loading">Loading modules</a>
1. <a href="#path">Path to programs</a>
1. <a href="#names">File names</a>

<a name="resources" />

### Requesting resources 
SLURM depends on scripts having opening lines starting with `#SBATCH`. These lines "request" resources to the scheduler - a node in certain partition, an amount of running time, memory to store intermediate files, etc. You'll have to delete these lines in **all scripts (Absolutely ALL!)** and request resources according to the specification of your system. If your system produces 'log' files after a process (in SLURM its name can be specified with `#SBATCH --out=`, as we did), be sure that it ends in extension ".log'. Why? Otherwise `clean.sh` won't detect them and your memory will clog with these files.

<a name="jobs" />

### Subordinate jobs
This pipeline depends heavily on SLURM dependencies. For instance

```
jobid_step1=`sbatch job1.sh`
jobid_step2=`sbatch --dependency=afterok:$jobid_step1 job2.sh`
sbatch --dependency=afterok:$jobid_step2 job3.sh
```
means `job2.sh` will run only after `job1.sh` has finished successfully; likewise, `job3.sh` will follow after `job2.sh`. On the other hand

```
for file in Data/*; do
 cmd="sbatch script_per_file.sh ${file}"
 jobids+=(`$cmd | cut -d ' ' -f 4`)
done

jobsnames=$(printf ":%s" "${jobids[@]}")
jobsnames=${jobsnames:1}

sbatch --dependency=afterok:$jobsnames script_final.sh
```

means `script_final.sh` will run only after all `script_per_file.sh ${file}` jobs invoked inside the for loop have finished.

The first scenario shows in the following scripts:

```
Code/testrate_fun.sh
```

and the second scenario in:

```
Alignment_Reads/master.sh
```

You'll have to figure out how to emulate this behavior on your system and edit the scripts appropriately.

<a name="loading" />

### Loading modules
In **all scripts**, delete all `module load` lines and load programs in the way specified in your system.

<a name="path" />

### Path to programs
You may have to define the path to some programs. If you need to specify the path to a program, look at the pipeline architecture to determine which scripts need editing.

<a name="names" />

### File names
As a convention, bam files should end with extension \*.unmapped.bam, e.g., `sample_anopheles_1.unmapped.bam`.

fastq files should be compressed in gz format and follow this naming convention: `sample1_1.fastq.gz`,`sample1_2.fastq.gz`, the first being the file the forward reads and the second the file with the reverse reads.
