# telomere-sequencing

## Description
This script was created for [Faurdal et al. (2027)](/https://doi.org/10.1101/2025.10.14.682034) to design primers for the inverted PCR of *Streptomyces* telomeres.

## Protocol
The methods were previously described in:
  
  - Fan Y et al., A self-ligation method for PCR-sequencing the telomeres of *Streptomyces* and *Mycobacterium* linear replicons. *J Microbiol Methods*, [2012](https://doi.org/10.1016/j.mimet.2012.04.012) and;
  - Algora-Gallardo L et al., Bilateral symmetry of linear streptomycete chromosomes. *Microb Genom*, [2021](https://doi.org/10.1099/mgen.0.000692).

Breifly:

1 µg of genomic DNA is digested with SmaI to create blunt-ended products.
Products are and concentrated in 90 µl Milli-Q water to which 10 µl of 1M NaOH is added to cleave the telomeric proteins.
The are neutralized with 1M HCl and buffered with 0.8M Tris. DNA is renatured with SSC and repurified.
DNA is then cicularised using T4 ligase.
Inverted PCR is then performed using the primers output by this pipeline.
The same primers can then be used for Sanger sequencing.

## Usage

`python autofan2.py <path_to_genbank_file>`

Simply point the script at your genbank file to run.

The script requires `Bio` and `primer3` to run correctly.

## Example output

The following output is produced if you run the pipeline on the genome assembly for *Streptomyces mirabilis* [NBC 00200](https://www.ncbi.nlm.nih.gov/nuccore/CP108127.1).

```
NBC_00200_0_leftF,TGTCAGGCAGGTTTTCGTGT,20,60.107410468332944,146
NBC_00200_0_leftR,AGGCCAGTTCCATAAAGCCC,20,60.03310933741176,146
NBC_00200_0_rightF,AGGCCAGTTCCATAAAGCCC,20,60.03310933741176,143
NBC_00200_0_rightR,TGTCAGGCAGGTTTTCGTGT,20,60.107410468332944,143
```
In order, the columns denote: suggested primer name, primer sequence, primer length, annealing temperature and primer3 score.

Note that the two sets are identical. This is the case for the vast majority of *Streptomyces* chromosomes and larger linear plasmids as they encode significant terminal repeats.

## Citation
If you found this repository useful, please cite:

Faurdal et al., Tying up loose ends: Recovering thousands of missing telomeres from Streptomyces and other Streptomycetaceae genomes. BioRxiv, [2026](/https://doi.org/10.1101/2025.10.14.682034).
