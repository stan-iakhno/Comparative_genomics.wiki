rast-create-genome --scientific-name "Streptococcus SPlAsmid_mode" --genetic-code 11 --domain Bacteria --contigs contigs.fasta > strept_pl.gto 
rast-process-genome < strept_pl.gto > strept_pl.gto2
rast-export-genome genbank_merged < strept_pl.gto2 > strept_pl.gbk