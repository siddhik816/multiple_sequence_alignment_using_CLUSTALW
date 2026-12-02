# Multiple Sequence Alignment Using CLUSTALW

## Overview

This practical describes the multiple sequence alignment of insulin protein sequences from five different species using CLUSTALW. The resulting alignment was examined to identify conserved and variable amino acid positions. Jalview was used to visualize the alignment, and PhyML was used to generate a phylogram.

## Objective

To compare insulin protein sequences from different species using multiple sequence alignment and examine sequence conservation and the relationships represented by the resulting guide tree and phylogram.

## Tools and Resources

- **GenomeNet / CLUSTALW** — submission of protein sequences and multiple sequence alignment.
- **Jalview** — colour-coded visualization of the aligned sequences.
- **PhyML** — phylogenetic tree construction using a maximum-likelihood approach.

## Dataset

The analysis used insulin protein sequences from five species:

- *Homo sapiens*
- *Aplysia californica*
- Hamster
- Ostrich
- Elephant

The sequence lengths reported in the practical were 110, 156, 51, 51 and 51 amino acids, respectively.

## Methodology

1. The five insulin protein sequences were prepared in Pearson (FASTA) format.
2. The sequences were submitted to the CLUSTALW service through GenomeNet.
3. Pairwise and multiple sequence alignment parameters were selected.
4. The alignment output and pairwise scores were examined.
5. The alignment was visualized using Jalview.
6. A phylogram was generated using PhyML and examined alongside the guide tree.

## Results

The practical reported the following pairwise alignment scores:

| Sequence pair | Alignment score |
|---|---:|
| 1:3 | 96 |
| 1:5 | 96 |
| 3:5 | 92 |
| 1:2 | 19 |

The guide-tree output displayed group scores of 807, 796, 753 and 377, with a reported total multiple-alignment score of 2135.

The alignment output showed identical, strongly similar and weakly similar amino acid positions, as well as variable positions and gaps. The Jalview visualization provided a colour-coded view of these alignment features.

## Interpretation

The alignment allowed comparison of conserved and variable amino acid positions across the five input sequences. Identical or similar positions may indicate residues that have been retained across the selected sequences, while variable positions show differences among them. Gaps were included in the alignment to accommodate insertions or deletions.

The guide tree was used to determine the progressive alignment order. Its displayed groupings are part of the alignment workflow and should not, by themselves, be interpreted as separate evolutionary groups. The PhyML phylogram displayed the relationships inferred from the submitted sequences.

Alignment scores are program-specific scores and are not percentages of sequence identity. The phylogenetic interpretation is limited by the small dataset and the differences in reported sequence lengths.

## Repository Contents

- **Multiple Sequence Alignment Using CLUSTALW.docx** — practical report containing the procedure, output figures, interpretation, discussion and conclusion.
- **README.md** — project overview, tools, workflow and summary of the reported results.

## Conclusion

Multiple sequence alignment of insulin protein sequences from five species was performed using CLUSTALW. Conserved and variable amino acid positions were examined, and the alignment was visualized using Jalview. The guide tree and PhyML phylogram were used to explore the relationships represented by the sequence data.
