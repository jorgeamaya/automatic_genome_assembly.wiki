# Pipeline architecture

1. <a href="#how">How the pipeline works</a>
1. <a href="#design">How the pipeline was designed</a>
1. <a href="#algorithm">Algorithm</a>

<a name="how" />

## How the pipeline works

This pipeline tries to find the best possible assembly using MITObim, assumed here to be assemblies with the lowest number of ambiguities. Reducing ambiguous calls depends on finding the right sub sampling rate. The reason why quality depends on sampling rate is that, while several copies of the mitochondrial genome can be present in a cell, there are only two copies of the nuclear genome; therefore, reads must be sub sampled to avoid conflicting overlap between mitochondrial reads and reads from the nuclear copy of the mitochondrial genome (For more information on the reasons behind sub sampling, read [MITObim](https://github.com/chrishah/MITObim) and [MIRA](http://mira-assembler.sourceforge.net/docs/DefinitiveGuideToMIRA.html) documentation). Then, what the pipeline does is testing increasing sampling rates until it finds the one that produces an assembly with no ambiguities. If it turns impossible to obtain an assembly with no ambiguities, the pipeline recommends the sampling rate that produces the assembly with the lowest number of ambiguities. This process is done individually for each sample.

Once the best sampling rate for each sample is available, the pipeline will produce a consolidated alignment based on assemblies produced with those sampling rates.

<a name="design" />

## How the pipeline was designed

The program contains a master.sh script that loads the files and distributes the jobs in your cluster. Each sample passes through four stages:
1. Sample_Reads: Subsample reads starting at rate 0.05.
2. Assembly_Reads: Assemble the sequence.
3. Alignment_Reads: Align the sequence to reference genome.
4. Quality_Evaluation: Evaluate the quality of the alignment (only of the coding region. See [[Why providing the length of the coding region (-l)|Running the pipeline]].)

If the assembly contains ambiguities, the process will restart from step one increasing the sampling rate by 0.05 at a time.

To produce the final alignment, steps one and two are run using the best sampling rate and, inside Alignment_Reads, an additional master.sh script is invoked to combine the sequences in a single file and perform the alignment.

<a name="algorithm" />

## Algorithm

<pre>
<b>Automatic_Genome_Assembly</b>
        master.sh
        master_retrieve.sh Python2: Invoke Code/retrieve_rate.py
        Code
                subordinate_def.sh: Perform the definitive assembly.
                subordinate_test.sh: Test for the best sampling rates. Schedule rerunning for samples that produce assemblies with ambiguities.
                testrate_fun.sh: Contain functions used by subordinate_def.sh and subordinate_test.sh.
                count_lines.sh: Produce file lines_in_fastq.csv with the number of lines in fastq.
                retrieve_rate.py: Collect the rates that produce the best assemblies.
                control.py: Deprecated.
                eval_assembly.py: Deprecated.

        <b>Sample_Reads</b>
                Data: Your samples in bam or fastq format. This are put here by master.sh
                Code
                        subordinate_for_fastq.sh Python2: Extract and subsample forward and reverse reads from fastq files.
                        subordinate.sh SAMtools1 Python2 picard2.13.2 Java1.8: Extract and subsample forward and reverse reads from bam files.
                        interleave-fastqgz-MITOBIM.py: Produce interleaved fastq file used by MITObim.
----------------Results:Subsampled files in fastq format
|
|       <b>Assembly_Reads</b>
--------------->Data
                Code
                        subordinate.sh SAMtools1 Perl5 Python2 MIRA4: Run the assembly.
                        manifest_force_IUPAC.conf: Produce backbone without ambiguities.
                        manifest_standard.conf: Produce backbone allowing ambiguous calls.
                        MITObim_force_IUPAC.pl: Run iterative assembly without ambiguities.
                        MITObim_standard.pl: Run iterative assembly allowing ambiguous calls.
----------------Results:MITObim output - the assemblies
|
|       <b>Alignment_Reads</b>
|               master.sh
--------------->Data
                Code
                        subordinate_final.sh: Extract the assembly.
                        subordinate_paral.sh Muscle3.8: Collect the assemblies in a single file and align them.
                        subordinate_test.sh Muscle3.8: Align each individual alignment to the reference.
----------------Results:The alignment per sample with the reference.
|
|       <b>Quality_Evaluation</b>
--------------->Data
                Code
                        subordinate.sh Biopython: Invoke control.py
                        control.py: Determine the number of ambiguities in the assembly.
                        eval_assembly.py: Deprecated
                Results: Files that report the number of ambiguities
</pre>

clean.sh scripts in all directories will remove \*.log files. These scripts should run in any Linux system and don't need editing.