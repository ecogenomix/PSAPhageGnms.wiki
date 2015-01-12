Trees generated for this analysis. Trees and metadata describing nodes were integrated in [iTOL](http://itol.embl.de/index.shtml).

## Phage terminase, large subunit (terL)
 1. An alignment was generated with [TCOFFEE](http://www.tcoffee.org) using the default BLOSUM62 substitution matrix.

 `t_coffee 2014_all_terL_PSA_relatives.faa -output=clustalw,phylip,fasta_aln,pir_aln
 `

 1. A maximum likelihood tree was generated using [raxml](http://sco.h-its.org/exelixis/web/software/raxml/index.html), the JTT amino acid substitution model, gamma model of rate heterogeneity and bootstrapped 1000 times.

 `raxmlHPC-PTHREADS -T 20 -f a -x 12345 -p 12345 -N 1000 -s 2014_all_terL_PSA_relatives_clustal_BLOSUM.phy -n  2014_all_terL_PSA_relatives_clustal_BLOSUM.raxml -m PROTGAMMAJTTF
`

The sequences used in the alignment: [2014_all_terL_PSA_relatives.faa](https://github.com/ecogenomix/PSAPhageGnms/blob/master/2014_all_terL_PSA_relatives.faa)  
The alignment:  
The metadata describing terL type: [terL_groups_itol_colorstrips.tsv](https://github.com/ecogenomix/PSAPhageGnms/blob/master/terL_groups_itol_colorstrips.tsv)  
The Genbank protein accessions: [terL_name_protein_map.csv](https://github.com/ecogenomix/PSAPhageGnms/edit/master/terL_name_protein_map.csv)

## Single-stranded DNA-binding protein (ssb)
`t_coffee 2011_newPSA_rels_ssb_bac_phage_seqs_noX2.fasta -output clustalw phylip fasta_aln pir_aln`

`raxmlHPC -m PROTGAMMAJTTF -p 333 -f a -s 2011_newPSA_rels_ssb_bac_phage_seqs_noX2_tcoffee.phylip -T 3 -x 777 -N 100 -n bs100`

## DNA polymerase A (DNApol)


## Host 16S tree
1. An alignment was generated using the [SINA](http://www.arb-silva.de/aligner/) web server.

The sequences used in the alignment:
The alignment: