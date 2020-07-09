> Welcome to the Comparative_genomics wiki!


`bwa index ref.fa`

`bwa mem ref.fa read1.fq read2.fq > strep.sam`

`samtools view -b -S strep.sam > strep.bam`

`samtools sort -o sorted.bam strep.bam`

`samtools index sorted.bam	`