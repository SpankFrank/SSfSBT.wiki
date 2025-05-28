Replacing ambiguous codes in FASTA/FASTQ-files.

The genomic nucleotides are adenine, cytosine, guanine and thymine, denoted as A, C, G and T.
When the identity of a nucleotide is uncertain, other characters can be used to denote them (see [IUPAC Codes](https://www.bioinformatics.org/sms/iupac.html). However, many bioinformatics tools do not accept FASTA/FASTQ-files using these codes.

Ambiguous codes are replaced with a randomly selected allowed base.<br>
The total number of replacements as well as the number of replacements per ambiguous code are reported.<br>
Additionally, a "uncertainty" is reported which is calculated as:<br>

$$
u = \frac{\Sigma_{ac} ap(ac)*(1-\frac{1}{pb(ac)})}{total~bases}
$$

* ac ≙ Ambiguous code
* ap(ac) ≙ Appearances of ac in all sequences
* pb(ac) ≙ Number of possible bases represented by ac


```
usage: unambiguous_codes [-h] [-t THREADS] in_file out_file

Replacing ambigouity codes in FASTA/FASTQ with A,C,G or T.

positional arguments:
  in_file
  out_file

options:
  -h, --help            show this help message and exit
  -t THREADS, --threads THREADS
                        Number of parallel threads [default: 1]
```