# Dataset

The course genome — an anonymised 23andMe v5 raw genotype file
(`anonymous_genome_v5_build37.txt`, ~16 MB, 631,455 SNPs, build GRCh37/hg19) — is
**distributed separately to enrolled students**, not committed to this repository.

Reasons it is kept out of git:
- Even with identifiers removed, genotype data is intrinsically personal and can in
  principle be re-identified (a point the course itself teaches in Week 7).
- A 16 MB text file bloats git history permanently.

**Instructors:** place the file here locally (it is listed in `.gitignore`) or hand it to
students via your LMS / a private link / in class. The notebooks expect it at
`data/anonymous_genome_v5_build37.txt`, or adjust the path at the top of each notebook.
