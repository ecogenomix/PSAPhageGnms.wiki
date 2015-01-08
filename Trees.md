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

## Host 16S tree
1. An alignment was generated using the [SINA](http://www.arb-silva.de/aligner/) web server.

The sequences used in the alignment:
The alignment: