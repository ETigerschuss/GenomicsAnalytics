# Genomics Analytics — Course Package

Teaching materials for **Genomics Analytics** (AI in Life Sciences & Bioinformatics),
M.Sc. Applied Data Science & AI. An 8-week course built around one real, anonymised
genome, with Day 1 teaching the biology from scratch for a data-science audience.

## Repository structure

```
slides/                  8 PowerPoint decks, one per teaching day
  Day1_From_DNA_to_Data.pptx            biology from scratch + project launch
  Day2_Data_Engineering_and_Features.pptx
  Day3_EDA_and_Unsupervised_Learning.pptx
  Day4_ML_for_Genomic_Prediction.pptx
  Day5_Deep_Learning_for_Genomics.pptx
  Day6_Foundation_Models_and_Generative_AI.pptx
  Day7_Responsible_AI_in_Genomics.pptx
  Day8_Final_Project_Briefing.pptx
  pdf/                   PDF of every deck (open anywhere, no PowerPoint needed)
notebooks/               hands-on core, pre-run with outputs
  01_Genome_Data_Structure_and_EDA.ipynb
  02_Heritage_and_Ancestry.ipynb
  03_Traits_and_Disease.ipynb
data/                    see data/README.md — the genome file is distributed separately
RESOURCE_GUIDE.md        databases, tools, project briefs, answer key, privacy notes
```

The root-level `GenomicsProject.ipynb`, `traits.ipynb`, `diseases.ipynb` and
`Introduction.md` are earlier project files and are left in place.

## Suggested path
1. Teach from **Day 1** (assumes zero biology — built for data scientists).
2. Run **Notebook 1** to load and understand the genome.
3. Students pick a project track (Heritage / Traits / Disease) → **Notebook 2 or 3**.
4. Use **RESOURCE_GUIDE.md** for databases, tools and the commercial-report comparison.
5. Wrap up with **Day 8** (assessment brief).

## Getting the slides intact (important)

The `.pptx` files are standard, valid PowerPoint. If a deck ever refuses to open after
downloading, the download was truncated/altered in transit — not the file itself. To get
a clean copy:

- **Clone the repo:** `git clone https://github.com/ETigerschuss/GenomicsAnalytics.git`
  (lossless), or use GitHub's green **Code → Download ZIP**.
- Avoid copying a file *out of* a ZIP preview without fully extracting it first.
- Every deck also has a **PDF** in `slides/pdf/` that opens in any viewer.

## The dataset
The course uses an anonymised 23andMe-style genome (identifiers removed). As the course
materials themselves stress, anonymised genotype data is still intrinsically personal and
can in principle be re-identified. The raw file is **not** stored in this repository; see
`data/README.md`.
