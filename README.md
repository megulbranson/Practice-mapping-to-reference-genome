# Practice-mapping-to-reference-genome
This repository is part of a final project for FISH694

For this assignment, I will be using the github repository lcwgs-guide-tutorial (https://doi.org/10.1111/mec.16077) to guide me through the process of preparing the SRA file to be mapped to the reference genome. 

I will first download the SRA file to the HPC, Chinook, and then use the SRA Toolkit to convert it to a FASTQ file. 
I will use Trimmomatic to remove the adapters, and then use bowtie2 to build reference index files, and map the FASTQ files to the indexed genome.

The SRA File is SRR7403958.
The reference genome is NCBI Accession GCA_040207255.2. Both can be found at NCBI.
