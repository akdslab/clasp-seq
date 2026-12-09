# CLASP-seq doublet-count matrices

Each CSV contains recovered TCR–pMHC doublet counts for one screen. The first column (`best_clone`) identifies the TCR. Each remaining column identifies a peptide and its presenting HLA allele. For example, `A0201_YLQPRTFLL` denotes YLQPRTFLL presented by HLA-A*02:01. A value of `0` means that no doublets were recovered for that pair in that screen.

| Screen | TCRs | Peptide–HLA columns | Recovered doublets |
|---|---:|---:|---:|
| [Viral screen 1](A0201_VDJ_Screen1.csv) | 165 | 28 | 879 |
| [Viral screen 2](A0201_VDJ_Screen2.csv) | 115 | 24 | 529 |
| [HLA-B*27:05 screen](AS2705.csv) | 104 | 312 | 1,030 |
| [HLA-B*27:04 screen](AS2704.csv) | 104 | 128 | 927 |

The two B*27 screens use the same manuscript AS identifiers for the 98 disease-associated TCRs and names for the six control TCRs. Each matrix preserves the peptide–HLA columns in its screen export, including control ligands.

**Figure 5G.** The paired comparison selected TCR–pMHC pairs with at least three recovered doublets in the B*27:05 screen. For AS TCRs, a library peptide whose B*27:04 column was omitted was scored as zero for this comparison. No fully assigned B*27:04 doublets carried those omitted peptides.

Sequencing read-processing pipeline coming soon.
