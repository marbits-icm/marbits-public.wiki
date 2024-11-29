# One-liners and other small commands and scripts that may help you in bioinformatics tasks

## Removing unwanted sequences from fasta file  

If you have a fasta file and you want to remove some unwanted sequences you may resort to samtools (or seqkit) and work your way up from there, indexing your file with `faidx` and "reversing" the list of unwanted sequences to get a list with the sequence IDs you actually want to keep.  

If your file is too large you can do it with an `awk` one liner as follows:  

```awk
awk 'BEGIN{while((getline < "seqsToDelete.ffn")>0)l[">"$1]=1}/^>/{f=!l[$1]}f' seqs.ffn
``` 
Note that your file holding the identifiers of the unwanted sequences does not have to use the `>` symbol.