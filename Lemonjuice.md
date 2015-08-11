# Description
_lemonjuice_ is a simple script for the encoding of multiple layers of text into DNA. The auxiliary script _steg_functions_ is required.

# Usage
Three text files are required as inputs; if fewer than three layers are to be encoded then the same file may be input for multiple layers. The output is a text file (fasta format) containing two DNA sequences of a DNA duplex, a top strand and a bottom strand, both in the 5'to 3' direction. These sequences can be split into lengths suitable for synthesis, have barcodes appended etc.

# Example usage
With three text files (ascii_1.txt, ascii_2.txt, ascii_3.txt) containing the words "BLACK", "WHITE" and "COLOR" respectively

`Rscript lemonjuice.R ascii_1.txt ascii_2.txt ascii_3.txt`

Outputs a text file 20150811_1412_lemonjuice.out:

> \>top_sequence|5' to 3'  
> ATA6A6TCATAATG55ATAAC5AGATA65CGGATA5G6GG  
> \>bottom_sequence|5' to 3'  
> 56GCGTAT66GGGTAT5TGGTTATGG6ATTATGAGTGTAT

---

_Lemon juice can be used to write a hidden message, possibly hidden between lines of a letter. Chemical treatment with iodine reveals the secret message._