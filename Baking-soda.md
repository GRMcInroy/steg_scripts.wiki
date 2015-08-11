# Description
_baking_soda_ is a simple script for the encoding of multiple layers of image information into DNA. The auxiliary file _steg_functions_ is required.

# Usage
Three image files are requires as inputs; if fewer than three layers are to be encoded then the same file may be input for multiple layers. Required positional arguments are:

1. Scanning direction ("horizontal", "vertical", "zigzag") for run length encoding (RLE)
2. Encoding method for RLE values ("gamma", "delta", "7bit"). The gamma and delta options are Elias encoding
3. Image 1 (.pbm format)
4. Image 2 (.pbm format)
5. Image 3 (.pbm format)
6. Split length (integer value). The images are originally encoded into one (long) duplex. This argument splits the original sequence into smaller fragments

The output is a text file (fasta format) containing a list of DNA sequences in the 5' to 3' direction. The sequences are of equal length to the sixth positional argument.

# Example usage

`Rscript baking_soda.R horizontal gamma Darwin.pbm Franklin.pbm Turing.pbm 72`

Outputs a text file 20150811_1644_bakingsoda.out:

> \>all top sequences|5' to 3'  
> ...  
> \>all bottom sequences|5' to 3'  
> ...  

---

_Baking soda can be mixed with water to make an invisible ink. The hidden message can be revealed by exposure to heat. _