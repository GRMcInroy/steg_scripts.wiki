# Description
_steg_decode_text_ is a script to retrieve information from DNA based storage media. The auxiliary script _steg_functions_ is required. Raw sequencing data may be converted into the correct form for _steg_decode_images_ with _raw2srga.sh_ or _raw2srga_barcodes.sh_.

# Usage
The working directly should be a folder containing output files from _raw2srga.sh_ or _raw2srga_barcodes.sh_. No other text files should be in this directory. The script will give warnings and terminate if certain arguments are not provided:

* `--length, -l` (the length of library members)
* `--start, -s` (the message start position within oligonucleotides)
* `--end, -e` (the message end position within oligonucleotides)
* `--seq/--oxBS/oxBS` (the run mode must be supplied)

Additional optional arguments may be supplied, including:

* `--qualitycut, -q` (the quantile below which data is excluded)
* `--mclist, -mc` (only used if run in --BS mode)
* `--lowerthreshold, -t1` (the lower threshold for binary assignment)
* `--upperthreshold, -t2` (the upper threshold for binary assignment)
* `--codestop, -stop` (a custom stop code)

Running the script will generate output files giving the binary sequence generated, the ascii text generated, and if run in `--oxBS` mode an R object containing a vector of 5mC positions. Supplying this filename with `--mclist` in BS mode will apply a cipher.

# Example usage
To view help and arguments:
`Rscript steg_decode_images.R -h`

To run in sequencing mode:    
`Rscript steg_decode_images.R --length 79 --start 7 --end 79 --seq`   
 
To run in oxidative BS mode and retrieve 5mC positions:    
`Rscript steg_decode_images.R --length 79 --start 7 --end 79 --oxBS` 
  
To run in BS mode and apply cipher at 5mC positions:   
`Rscript steg_decode_images.R --length 79 --start 7 --end 79 --BS --mclist 20150811_1706_mC_list`    