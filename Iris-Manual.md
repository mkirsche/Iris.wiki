# Iris Manual

## Overview

Iris (Implement for Refining Insertion Sequences) is a tool for improving structural variant (SV) calls.  For a given sample, it processes all SV calls, incorporating each call’s supporting reads to obtain more accurate breakpoints and novel sequences.

### Inputs

Iris requires three input files:
A VCF file containing the set of SV calls for a given sample
A BAM file (with associated index) containing the long read alignments which were used to produce the SV calls
A FASTA file containing the reference genome against which the variants were called

### Outputs

Iris produces an additional VCF file in which each insertion call is replaced with a new variant call having updated breakpoints and sequence.

## Usage

### Compilation

``./build.sh``

### Running

``./run.sh [args]``

Running with no arguments will display a usage menu outlining the parameters listed below.

### Command Line Parameters

#### Input/Output Locations (required)
* *genome_in* - reference genome
* *vcf_in* - existing SV calls
* *reads_in* - long read alignments
* *vcf_out* - file to write new SV calls to

#### Dependency Paths

Iris allows the user to specify the locations of dependencies (if not specified they are assumed to be on the user’s path)
* *samtools_path* - path to samtools
* *minimap_path* - path to minimap2
* *racon_path* - path to racon
* *ngmlr_path* - path to ngmlr.  It is not used by default, but can be optionally substituted for minimap2.
* *falconsense_path* - path to falconsense. It is not used by default, but can be optionally substituted for racon.

#### Input Filtering

By default, Iris attempts to process all insertions (except for those which are very long - see Output Format), but retains the original call if the refined sequence and/or position it finds differ too much from the original values. This behavior can be modified with the following parameters
* *min_ins_length* - the minimum length a refined insertion must be (default 30)
* *max_ins_dist* - the farthest the start point of a refined insertion can be from the variant's original position (default 100)
* *max_len_change* - the largest proportion by which the length of an insertion sequence can change (default 0.25)
* *--also_deletions* - try to refine deletions as well as insertions.  This is not used by default because deletions don't have a novel sequence to refine so only the breakpoints would be changed.

#### Output Format
* *padding_before* - how many padding bases from the reference to output in the REF/ALT fields before the insertion sequence (default 1 per VCF standard)
* *padding_after* - how many padding bases from the reference to output in the REF/ALT fields after the insertion sequence (default 0 per VCF standard)
* *max_out_length* - the maximum SV length to include in the output VCF (default 100k)
* *--keep_long_variants* - for long variants, instead of discarding them, retain the original call, even if it is not compliant with VCF standards

#### Additional Runtime Settings

* *threads* - the number of threads to use for processing multiple variants in parallel (default 4)
* *genome_buffer* - how many bases of the reference genome to use for aligning the refined sequence back to the reference (default 100k)
* *--rerunracon* - run racon polishing twice to improve sequence accuracy at the expense of additional runtime
* *--ngmlr* - use ngmlr instead of minimap2
* *--falconsense* - use falconsense instead of racon
* *--resume* - reruns Iris based on resultsstore.txt from a previous run with the same output directory

#### Intermediate Output Files

Iris creates an output directory in which it stores intermediate files, as well as logging information.  The directory location and filenames can be changed as follows

* *out_dir* - the name of the output directory to create (relative to the working directory from which Iris is run).  If none is specified, the intermediate outputs will be placed in the working directory.
* *log_out* - the name of the file to output logging/status information to
