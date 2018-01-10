# Running the pipeline

1. <a href="#command">Command line</a>
1. <a href="#running">Running the program?</a>
1. <a href="#trouble">Trouble shooting and recommendations</a>

Check the [[pipeline architecture|Pipeline Architecture]] to understand how the program works and what to expect.

<a name="command" />

## Command line

**All parameters are mandatory!** The program will refuse to run if ANY parameter is missing - it will also inform about the missing parameter and show instructions-. Invoke the help page on screen with ./master.sh -h.

<pre>
<b>NAME</b>
master.sh -- program that automatize the assembly of mitochondrial genomes (and other small sequences) using MITObim

<b>USAGE</b>
master.sh [-h] -m [test|final|redo] -b [standard|force_IUPAC] -i [standard|force_IUPAC] -d path/to/data -r path/to/reference -l sequence_length

where:
    -h show this help text
    -m [test|final|redo] pipeline mode.
        test: test the best sampling rates.
        final: obtain the final alignment.
        redo: test the best sampling rates for samples that did not work (you can try more stringent -b and -i flags.)
    -b [standard|force_IUPAC] specify the methodology that will be used to deal with ambiguities when stablishing the backbone
        standard: allows for ambiguities
        force_IUPAC: forces IUPAC consensus when ambiguities are found
    -i [standard|force_IUPAC] specify the methodology that will be used to deal with ambiguities during the iterative assembly steps
        standard: allows for ambiguities
        force_IUPAC: forces IUPAC consensus when ambiguities are found
    -d address to the directory with reads in bam of fastq.gz format
    -r address to the reference genome
    -l reference length without control region. Equivalent to the portion of the reference that will be used to evaluate the quality of the assembly.
</pre>

<a name="running" />

## Running the algorithm

1. Run the program in test mode. If you are lucky and all your samples assemble, after no more jobs are running, move to step 2.
2. Run the program again, with the same commands, but in final mode.
3. Retrieve the results:

<pre>
Sample_Reads/Results:Sub sampled files in fastq format (in tar format)
Assembly_Reads/Results:MITObim output - the assemblies (in tar format)
Alignment_Reads/Results:Each sequence in fasta format
<b>Alignment_Read/Results/seqs.fasta: All sequences in the same file before alignment</b>
<b>Alignment_Read/Results/final_alignment.fasta: The final alignment</b>
Quality_Evaluation/Results: Files with the number of ambiguities found for each sample at each sampling rate.
terminated.csv: The sampling rate for each sample at which there were 0 ambiguities (or the lowest number).
redo.csv: Samples that failed or were missing (See 4.)
</pre>

4. If some of samples produce assemblies with ambiguities or didn't assemble at all, you can give them another go running the program in mode redo. (Caveat: Quality_Evaluation/Results for samples processed in the previous run will disappear. Consider making a copy of these files.)
5. Once you're satisfied with the files found in terminated.csv, run the pipeline in final mode.

<a name="trouble" />

## Trouble shooting and recommendations

### Verifying progress

1. Tip: Run ./master_retrieve.sh while the pipeline is running to produce the terminated.csv and redo.csv files and get a glimpse on how many files have gone to completion, then decide if stopping the current processes and running the program in final mode. Running master_retrieve.sh won't generate any conflict with other processes, just bear in mind that the terminated.csv and redo.csv files will be updated when running the pipeline in final mode.

### When things don't run...
2. Some samples may never produce results (maybe the quality of reads isn't good.) My recommendation is: first, try to get as many samples as you can; then, if there are samples that are indispensable for your study, try to run the pipeline on one at a time and keep an eye on Quality_Evaluation/Results. If you don't get anything, look in the Results directories for each step and find where things went awry. The \*.log in each directory can also be of utility to find errors.
3. If you are feeding the pipeline with fastq files and aren't getting anything in Quality_Evaluation/Results, the headers in your fastq files could be the problem. To be taken by MITObim, fastq files must, first, have headers with structures *@reads.1/1* and *@reads.1/2* for the forward and reverse reads, and second, the third line of each read must be + and nothing else. If you suspect these are your problems, untar one file from Sample_Reads/Results and check. If the files don't match what is described above, edit Sample_Reads/Code/subordinate_for_fastq.sh to fix the format (I tried to handle this problem with a very general regex, but some combinations may have flown over my head.)

### Choosing the assembly modes
4. Selecting an assembly mode depends on how strict you want to be with you ambiguities. From less to more strict, the parameters are:

```
-b standard -i standard #Allow ambiguities in all stages. Untested.
-b standard -i -b force_IUPAC #Allow ambiguities during the iterative extension of the assembly. Untested.
-b force_IUPAC -i standard #Allow ambiguities only in the backbone. Recommended.
-b force_IUPAC -i force_IUPAC #Don't allow ambiguities at any stage. Recommended.
```

### Why provide the length of the coding region (-l)
5. MITObim produces terrible results when assembling the d-loop. For this reason, this section of the genome is not considered during the assembly quality check and the program must be informed where to make cut. For example, the [Agamp3 mitochondrial reference genome](https://www.ncbi.nlm.nih.gov/nuccore/309056/) has its last coding base on position 14844; therefore, the user must provide parameter `-l 14844`. The final alignment will contain the d-loop, though. It's up to the user what to do with it. Also, if you want to use all your reference sequence for the quality check, simply provide it full length.

### Adapting the pipeline to your input format
6. [MITObim](https://github.com/chrishah/MITObim) has to know the technology used to produce your data. This pipeline is pre-designed to run with SOLEXA. If you're using a different technology, edit the Assembly_Reads/Code/manisfest\*.conf files accordingly. More info on that [here](http://mira-assembler.sourceforge.net/docs/DefinitiveGuideToMIRA.html).