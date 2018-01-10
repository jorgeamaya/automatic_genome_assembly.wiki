# Running the pipeline in another SLURM system

I designed these scripts to run on the HPCC of the University of Groningen, which uses SLURM Version 16.05. You may have to edit some lines to get the scripts running on another cluster. Here, I provide instructions on where to look at and what to change. [[The change may be trickier if your cluster runs a different scheduler|Migrating the pipeline to a non-SLURM system]]. Nonetheless, if you are in need of adapting these scripts, write me an email and I'll be happy to help in what I can.

Review [[the program architecture|Pipeline architecture]] before doing editing the scripts.

## General guidance

1. <a href="#what">File names</a>
1. <a href="#purpose">Requesting nodes and time</a>
1. <a href="#loading">Loading the right modules</a>
1. <a href="#path">Path to programs</a>
1. <a href="#job">Job limits</a>

<a name="file" />

### File names

As a convention, bam files should end with extension \*.unmapped.bam, e.g., `sample_anopheles_1.unmapped.bam`.

fastq files should be compressed in gz format and follow this naming convention: `sample1_1.fastq.gz`, `sample1_2.fastq.gz`, the first contains the forward reads and the second the reverse reads.

<a name="purpose" />

### Requesting nodes and time

I used two types of partitions: short and regular. 'short', in our cluster, performs jobs that are expected to last 30 minutes or less; 'regular' can run jobs to up to 7 days. **Change the opening lines of all scripts (Absolutely ALL!)** to match the partition names in your system. Look for lines starting with `#SBATCH --partition=`. Choose partition types that best match the originals, i.e., replace `short` with whatever partition in your system runs smalls jobs and `regular` with that for heavier computation. Choosing the right partitions will improve the pipeline performance.

System administrator may enforce memory and time limits - if needed, modify lines starting with `#SBATCH --time=` and `#SBATCH --mem=` to match those limits.

<a name="loading" />

### Loading the right modules

Most likely, modules' names in another system will differ from those in ours. Find equivalent modules and replace the names after `module load` in **all scripts**.

<a name="path" />

### Path to programs

This is a quirk of some SLURM system: you may have to define the path to some programs. Picard is the program for which I have seen this problem happening the most; muscle comes afterwards. It shouldn't be a problem with Python or Perl, but who knows... If you need to specify the path to a program, look at the pipeline architecture to determine which scripts need editing.

<a name="job" />

### Job limits

System administrator may limit the number of jobs an user can send at once. The pipeline will schedule a maximum of five jobs per sample at a time; therefore, if there are, lets say, 1000 samples, a pessimistic estimate is that you'll put 5000 jobs in the queue (of course, this is a rough estimate - sample1 may have finished by the time sample999 gets to start.) Subdivide your data set if you are in risk of hitting the system's quota.
