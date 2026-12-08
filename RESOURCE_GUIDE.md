# Genomics Analytics — Course Resource Guide

*AI in Life Sciences & Bioinformatics · M.Sc. Applied Data Science & AI*

This guide is the companion to the slide decks and the three Jupyter notebooks. It collects every open-source database, tool, and reference you need for the labs and the final project, plus the project briefs, the genome "answer key", and the data-privacy explanation. **Everything here is free and open** — cite your tools and databases as part of your work.

---

## How to use this course package

| Deliverable | What it is |
|---|---|
| `anonymous_genome_v5_build37.txt` | The real, anonymised genome (631,455 SNPs) every project analyses |
| `Day1` … `Day8` decks | One slide deck per teaching day (Day 1 = biology from scratch) |
| `01_Genome_Data_Structure_and_EDA.ipynb` | Load, QC, and explore the genome |
| `02_Heritage_and_Ancestry.ipynb` | Maternal/paternal lineages + admixture (project track 1) |
| `03_Traits_and_Disease.ipynb` | Trait & risk variants, APOE, polygenic reality (tracks 2 & 3) |
| `RESOURCE_GUIDE.md` | This document |

**Suggested order:** read Day 1 → run Notebook 1 → pick a project track → run Notebook 2 or 3 → use the databases below to deepen and validate → compare against the commercial reports → write up.

---

## 1 · The dataset, and what "anonymised" means

**Source.** A 23andMe **v5** SNP-array export. Reference build **GRCh37/hg19**. Genotypes are reported on the **+ strand**. 631,455 genotyped positions across chromosomes 1–22, X, Y, MT.

**What we removed.** Donor name (it appeared only in the original filename and header), the file UUID, the data signature hash, the export timestamp, and the personalised account-download URL token.

**What we kept, and why.** All genotype calls — including X, Y, and mitochondrial positions — because they are essential for the heritage project (Y → paternal line, MT → maternal line) and for trait/disease analysis. Removing them would defeat the course.

> **Be honest about the limit.** Stripping identifiers makes the file *pseudonymous*, **not** truly non-identifiable. A genotype profile is intrinsically personal: a few dozen SNPs can re-identify an individual, and relatives can be matched even if they never tested. Treat this file as **sensitive data** under your course data-use agreement, and revisit the implications in Week 7. This honesty *is* part of the lesson.

**Consent.** This is the instructor's own genome, shared deliberately for teaching, with disease/APOE analysis explicitly permitted — framed throughout as **risk, never diagnosis**.

---

## 2 · Project briefs — pick one track

All teams analyse the **same** genome. Every track must (a) perform EDA, (b) build an analysis/model, (c) interpret responsibly, and (d) compare against the relevant commercial report.

### Track 1 — Heritage / Ancestry
**Question:** Where does this genome's ancestry point, on the maternal line, paternal line, and overall?
- Maternal: mitochondrial haplogroup (mthap / HaploGrep).
- Paternal: Y haplogroup (yhaplo), with an honest resolution caveat.
- Admixture: ADMIXTURE / G25 against public reference panels (extension).
- **Compare to:** Ancestry and 23andMe origins / haplogroup calls.

### Track 2 — Traits
**Question:** Which visible/measurable traits can you predict, and how confident should you be?
- Eye colour, lactase persistence, earwax type, bitter taste, muscle-fibre type, skin pigmentation.
- Contrast clean single-SNP traits with polygenic ones.
- **Compare to:** Genomelink trait reports.

### Track 3 — Disease risk & pharmacogenomics
**Question:** What does this genome say about common-disease risk and drug metabolism — responsibly?
- Risk variants (T2D, CAD, urate, BMI, nicotine), APOE, and CYP pharmacogenes.
- Risk as probability; PRS concept; the "right not to know".
- **Compare to:** 23andMe health predisposition reports.

**Deliverables (all tracks):** a reproducible Jupyter notebook, a technical report (methods, results, limitations, ethics), and a 10-minute presentation of the implications.

---

## 3 · The answer key (real genotypes in this file)

Targets your pipeline should recover. Genotypes are on the **+ strand of GRCh37** — mind the strand when matching external databases (see the `rs4988235` note).

| rsid | Gene / locus | Trait / condition | Genotype | Quick read |
|---|---|---|---|---|
| rs12913832 | HERC2/OCA2 | Eye colour (strongest SNP) | **GG** | brown (likely) |
| rs4988235 | MCM6/LCT | Lactase persistence | **GG** | low persistence — **+strand!** persistence allele is A here (= T on the other strand) |
| rs17822931 | ABCC11 | Earwax / body odour | **CC** | wet earwax |
| rs1815739 | ACTN3 | Muscle fibre (R577X) | **CC** | power/sprint-associated |
| rs1426654 | SLC24A5 | Skin pigmentation | **AA** | lighter allele (European near-fixed) |
| rs713598 | TAS2R38 | PTC bitter taste | CC | taster (strand-dependent) |
| rs7903146 | TCF7L2 | Type-2 diabetes | CT | 1 risk allele |
| rs9939609 | FTO | BMI / obesity | TT | check risk-allele orientation |
| rs1333049 | 9p21 (CDKN2A/B) | Coronary artery disease | GG | check risk-allele orientation |
| rs1801133 | MTHFR (C677T) | Folate metabolism | GG | — |
| rs2231142 | ABCG2 | Serum urate / gout | GG | — |
| rs16969968 | CHRNA5 | Nicotine dependence | GG | — |
| rs429358 + rs7412 | APOE | Alzheimer's / lipids | **CT, CC** | **APOE ε3/ε4** — one ε4 allele; handle as risk, not diagnosis |
| rs1799853 | CYP2C9*2 | Warfarin/NSAID metabolism | CT | pharmacogenomics |
| rs4244285 | CYP2C19*2 | Clopidogrel activation | AG | pharmacogenomics |

> **APOE is the ethics centrepiece.** ε3/ε4 means one ε4 allele (a population-level risk increase for Alzheimer's). Present it as probability, discuss the "right not to know", and never as a personal prognosis.

---

## 4 · Open-source databases

Annotated, free, and the backbone of any genomics analysis.

| Database | Use it for | URL |
|---|---|---|
| **dbSNP** | Canonical reference for SNP IDs (rsids), alleles, positions | ncbi.nlm.nih.gov/snp |
| **ClinVar** | Clinical significance of variants (pathogenic ↔ benign) | ncbi.nlm.nih.gov/clinvar |
| **Ensembl** | Genome browser, gene models, variant effect predictor (VEP) | ensembl.org |
| **GWAS Catalog** | Curated trait↔variant associations **with effect sizes** (build PRS) | ebi.ac.uk/gwas |
| **SNPedia** | Community annotations of SNP phenotypes (useful, sometimes outdated — verify) | snpedia.com |
| **Open Targets** | Target–disease association evidence | platform.opentargets.org |
| **PharmGKB** | Pharmacogenomics: variant–drug relationships, CPIC guidelines | pharmgkb.org |
| **gnomAD** | Population allele frequencies (is "my" variant common or rare?) | gnomad.broadinstitute.org |
| **1000 Genomes / IGSR** | Reference genotypes & populations for ancestry/admixture | internationalgenome.org |
| **OMIM** | Mendelian gene–disease catalogue | omim.org |
| **UCSC Genome Browser** | Visualise any locus across many annotation tracks | genome.ucsc.edu |

---

## 5 · Analysis tools & websites (genotype interpretation)

| Tool | What it does | Notes |
|---|---|---|
| **`snps`** (apriha) | Reads 23andMe & many formats natively; infers build & sex; remaps builds | The recommended Python entry point — `pip install snps` |
| **`lineage`** (apriha) | Relative-matching / shared-DNA analysis built on `snps` | Open-source |
| **Promethease** | Genome report from SNPedia | Low-cost (~$12), fast, comprehensive |
| **GenVue Discovery / Genetic Genie** | ClinVar-based report from raw data | Free; deletes data after processing |
| **GenomeInsight** | Web report from uploaded raw data | Free tier |
| **Genomelink** | Trait & ancestry reports (the trait-track comparison) | Freemium |
| **GEDmatch** | Admixture calculators + relative matching | Upload-based |
| **Genoplot** | Admixture / G25 / qpAdm fine-scale modelling | Community standard for European ancestry |
| **scikit-allel** | Large-scale variation analysis arrays in Python | For when you outgrow text parsing |

---

## 6 · Haplogroup tools (heritage track)

**Maternal (mtDNA)**
- **James Lick `mthap`** — `dna.jameslick.com/mthap` — upload a 23andMe file, get a PhyloTree-based mtDNA haplogroup in the browser. *No install.* Best first stop.
- **HaploGrep / haplogrep-cmd** — `haplogrep.i-med.ac.at` — scriptable, PhyloTree-based.

**Paternal (Y)**
- **`yhaplo`** — `github.com/23andMe/yhaplo` — open-source Y-haplogroup caller from 23andMe; takes 23andMe-format input directly.
- **Y-SEQ Clade Finder / Morley predictor / Cladefinder** — web predictors for extracted Y-SNP calls.

> **Resolution caveat (state it in your report).** Consumer arrays carry relatively few Y markers. The deepest paternal branch you can usually *confirm* for European samples is around **R-M269**; tools may propose deeper sub-clades, but treat those as tentative. Broad mtDNA letters (e.g. `H`, `U5`, `K1`) are robust; deep sub-levels need confirmation.

---

## 7 · Python libraries (labs)

| Library | Role | Weeks |
|---|---|---|
| **pandas / NumPy** | Load, clean, reshape genomic tables | All |
| **Biopython** | Parse FASTA/FASTQ, query databases, handle sequences | 2 |
| **scikit-learn** | Encoding, PCA, clustering, supervised ML, metrics, SHAP-ready models | 2–4 |
| **Seaborn / Matplotlib** | EDA, heatmaps, clustermaps | 1–3 |
| **Plotly** | Interactive embeddings (rotate/hover) | 3 |
| **umap-learn** | UMAP dimensionality reduction (single-cell scale) | 3 |
| **XGBoost** | Gradient-boosted trees (often best on tabular genomics) | 4 |
| **SHAP** | Per-prediction explainability | 4, 7 |
| **TensorFlow/Keras, PyTorch** | Deep learning, 1-D CNNs on DNA | 5 |
| **Hugging Face `transformers`** | Pretrained DNA/protein models (DNABERT, ESM) | 6 |
| **`snps`, `lineage`, scikit-allel** | Consumer-genomics parsing & large-scale variation | project |

Install pattern (Colab): `!pip install snps yhaplo umap-learn xgboost shap` (add others as needed).

---

## 8 · Reference course: DIY.transcriptomics

**DIY.transcriptomics** — Dr. Dan Beiting, University of Pennsylvania — `diytranscriptomics.org`

A free, open, end-to-end **RNA-seq** course in R/Bioconductor (bulk and single-cell). We reference it directly for the **expression-data** side of Weeks 2–3: going from raw reads to a clean count matrix, then EDA, PCA, heatmaps, and clustering on expression. Its philosophy — modular scripts, transparent EDA, real datasets, full reproducibility — is the model we borrow for this course.

- **Lectures:** free online.
- **Code:** clonable GitHub repo (`DIYtranscriptomics`).
- **Companion paper:** Beiting *et al.*, *mBio* (2021), "An Open-Source Toolkit to Expand Bioinformatics Training in Infectious Diseases," doi:10.1128/mbio.01214-21.
- **Attribution:** credit DIYtranscriptomics.org and Dr. Beiting when you use its materials.

*Note:* DIY.transcriptomics covers **transcriptomics** (RNA expression), which is complementary to this course's **DNA genotype** data — together they span the two most common data types you'll meet.

---

## 9 · Syllabus → resource map

| Week | Topic | Primary resources |
|---|---|---|
| 1 | Genomics & data intro | Notebook 1; dbSNP, Ensembl; Day 1 deck |
| 2 | Data engineering & features | Biopython, pandas, scikit-learn; **DIY.transcriptomics** (expression matrices) |
| 3 | EDA & unsupervised | scikit-learn, Seaborn, Plotly, umap-learn; **DIY.transcriptomics** (PCA/clustering) |
| 4 | ML for prediction | scikit-learn, XGBoost, SHAP; GWAS Catalog (labels/effects) |
| 5 | Deep learning | TensorFlow/Keras, PyTorch |
| 6 | Foundation & generative | Hugging Face (DNABERT, ESM); AlphaFold DB |
| 7 | Responsible AI | ClinVar, gnomAD; APOE case; GDPR & re-identification reading |
| 8 | Assessment | All notebooks + this guide; commercial reports for comparison |

---

## 10 · A note on citation & reproducibility

Part of every grade. When you use a tool or database, **cite it** (name, version, URL/DOI, access date). Make your notebook **rerunnable** from a clean environment: pin versions, set random seeds, and document every cleaning decision. Reproducibility and honest uncertainty are valued here above a flashy result that no one can repeat.

*Stand on the shoulders of giants — and say whose shoulders they were.*
