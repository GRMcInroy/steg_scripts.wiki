# Description
Preprocessing pipeline used to trim adapter sequences and low quality reads from raw fastq files (from Illumina sequencing). Trimming is performed with parts of the fastx-toolkit from the [Hannon Laboratory](http://hannonlab.cshl.edu/fastx_toolkit/). The trimmed files are then split by in-line barcodes supplied in auxiliary files. Split files are then aligned to each other with a short reference global aligner from [Dario Beraldi](https://github.com/dariober/bioinformatics-cafe/tree/master/eclipse/ShortRefGlobalAligner).

# Usage
In a working directory containing the fastq files, create one subdirectory containing reference files and another containing barcode sequences. Pass the fastq file to the script, for example via cat, and supply the adapter index employed.

# Example usage
The number of barcodes searched for is hardcoded into the script. The `for` loops in lines 120 and 134 must currently be altered to match the number of barcodes in the user supplied wd/barcodes/barcodes.txt file.
In a directory create two subdirectories containing the reference files and barcode files, which in the first instance would be the same.    

`wd/barcodes/ ` should contain two text files with barcodes in the tab separated format. The names should be edited in the script at lines 25 and 27 (or change to command line positional arguments with $2 and $3). One file should contains the barcode sequences, and another their reverse complements. The forward barcodes will be searched for at the beginning of the line (the 5' terminus) and the reverse complement barcodes at the end of line (the 3' terminus). For a full explanation see the _fastx-toolkit_ [homepage](http://hannonlab.cshl.edu/fastx_toolkit/commandline.html#fastx_barcode_splitter_usage). 

In fwd_barcodes.txt
> 1 ATCGATCG  
> 2 TAGCGATG  
> 3 CAGGCATT    

In rev_barcodes.txt
> 1 CGATCGAT  
> 2 CATCGCTA  
> 3 AATGCCTG    

`wd/reference/` should contain as many text files as there are references, with each being in the format:
> \> ref1  
> ATCGATCGNNNNNNNNNNNNNNNNNNNN  

The number of Ns corresponds to the length of library members minus the barcode length.    

Then pass the file to the script:  
`cat file.fastq | raw2srga_barcodes.sh 12`