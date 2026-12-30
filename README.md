# 🧬 AI Genome Comparative Analyzer

## 🚀 Overview
The **AI Genome Comparative Analyzer** is a Streamlit-based bioinformatics application designed to analyze, compare, and interpret genome sequences using computational biology and offline, rule-based summaries.

It processes FASTA/FNA files and generates detailed reports including genome statistics, GC content, mutation analysis, protein translation, codon usage, and AI-based biological interpretation.

## LIVE DEMO 
https://ai-genome-analyzer-cqf5vncs64uxxazcqmbvmu.streamlit.app/

---

## ✨ Features

- 🧬 Upload and parse FASTA / FNA genome files
- 📊 Genome statistics (size, contigs, N50, quality)
- 🧪 GC and AT content analysis
- 🔬 Genome comparison between two sequences
- ⚠️ Mutation detection (SNPs, insertions, deletions)
- 🧫 Protein translation analysis
- 🧬 Codon usage analysis
- 🤖 AI-powered biological interpretation
- 📄 Auto-generated PDF reports
- 📥 Export results as CSV and JSON
- 📈 Interactive visualizations using Plotly
- 🌐 Streamlit web-based UI

---

## 🛠️ Tech Stack

- Python 🐍
- Streamlit ⚡
- Biopython 🧬
- Pandas 📊
- Plotly 📈
- ReportLab 📄

---

## WORK FLOW

Upload Genome A + Genome B
        ↓
FASTA Parsing (Biopython)
        ↓
Genome Statistics + GC Analysis
        ↓
Genome Comparison + Mutation Detection
        ↓
Protein Translation + Codon Usage
        ↓
AI Biological Interpretation
        ↓
Generate PDF / CSV / JSON Reports


## Run locally

From the repository root, in a fresh Python environment, run

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## How to interpret similarity

[The comparison module](modules/genome_compare.py) compares corresponding positions up to the shorter length. For ATGC and ATGCAA, all four compared positions match. The score is 100% and the length difference is two bases.

Check both quantities. An insertion near the start can shift later positions. This score does not establish evolutionary relatedness. [The interpretation module](modules/ai_interpreter.py) uses predefined rules.
