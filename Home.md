Welcome to the TARA-searches wiki!

Look into TARA's 16s ([Sunagawa](https://www.nature.com/articles/s41467-017-02342-1)) and 18s ([De Vargas](https://science.sciencemag.org/content/sci/348/6237/1261605.full.pdf)) to inspect protists and proteins.

1. Use the processed [TARA databases](http://taraoceans.sb-roscoff.fr/EukDiv/) _not_ the raw ones
2. Examine the v9 rDNA for OTUs and find confidence.
* According to TARA W8, OTU_purity for Phaeocystis is 99.9639. There is only one hit for Phaeocystis.

3. Eukaryotic metatranscriptomics 
4. Unigene sequence database -- A unigene is a gene that is unique to a specific species (OTU). This database has 116 million unigenes and it a large file
5. Do a BLAST search of my Phaeo genes against the unigenes files
6. How to do a BLAST search against my own database? Create a conda environment, install blast and biophythone, format the blast database, use **blastN,P,X** to search, create an output format flag to put the data into a tab delimited file
7. Proteic domain identification / Unigene cluster composition and properties

9. Compare TARA vs NCBI, make sure there are two positives and no false positives
10. Search in nucleotide space, be vary of the e-value
11. Search methionine synthase pathways and also think about Hummer (markov model based search that does a protein alignment and recruits similar protein sequences. NB: it is less conservative than NCBI Blast)
12. Search W2 data for all possible Phaeo species (do a GREP search for Phaeocystis)

* [De Vargas "Eukaryotic diversity in the sunlit ocean](http://taraoceans.sb-roscoff.fr/EukDiv/)
* ["Global Ocean Atlas of Eukaryotic Genes"](https://www.nature.com/articles/s41467-017-02342-1)
* [Sunagawa "Structure and function of the global ocean microbiome](http://ocean-microbiome.embl.de/companion.html)
* [Eukaryotic Diversity TARA](http://taraoceans.sb-roscoff.fr/EukDiv/)
* [TARA Eukaryotic Gene Catalog](https://www.genoscope.cns.fr/tara/)
* [Heatmap of Cosmopolitan OTU distribution](http://taraoceans.sb-roscoff.fr/EukDiv/data/Database_W7_Cosmopolitan_OTUS_distribution.pdf)