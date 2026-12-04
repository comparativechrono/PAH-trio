# MDT simulation data: the TRIO-E family

These are exome sequencing reads from a family of three, for the Scrum E and Kanban E teams in the MDT simulation, Voyage to planet Jupyter. The proband, TRIO-E_2-1, is a 34-year-old woman who was diagnosed with pulmonary arterial hypertension (PAH) this year. Her KCO is normal. Her father (TRIO-E_1-2), who is 64, and her mother (TRIO-E_1-1), who is 61, have not been diagnosed with PAH, and there is no known family history of it.

The data are for teaching. They are based on publicly available sequencing data from volunteers who consented to its open use, with changes made for this course, so they don't come from a real patient.

## Files

| File | What it is |
|---|---|
| `data/proband/TRIO-E_2-1_R1.fastq.gz`, `data/proband/TRIO-E_2-1_R2.fastq.gz` | Reads from the proband |
| `data/parents/TRIO-E_1-2_R1.fastq.gz`, `data/parents/TRIO-E_1-2_R2.fastq.gz` | Reads from the father |
| `data/parents/TRIO-E_1-1_R1.fastq.gz`, `data/parents/TRIO-E_1-1_R2.fastq.gz` | Reads from the mother |
| `md5sums.txt` | Checksums, so you can check the files downloaded completely (`md5sum -c md5sums.txt`) |

## About the reads

- Whole-exome capture, sequenced on an Illumina HiSeq 2500 as 2 × 126 bp paired-end reads. Unlike the genome data you used in the practicals, the reads cluster on the exons, with little coverage between them.
- The files contain only the reads from the six regions of the course data. Over the coding exons the depth is about 110x.
- All three samples were sequenced on lane 7 of flowcell CBE2MANXX, as the read names show. Give each sample its own read group.
- Use the course reference genome, `~/GM5_family/reference/GRCh38_GM5.fa`. It already has the indexes that BWA and GATK need.
- The reads cover the same regions as the course data, so the course's own resource files in `~/GM5_family/resources` work for every step that takes regions, known sites or gene annotation, as they do in the Practical 7 pipeline.
