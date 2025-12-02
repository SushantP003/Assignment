# Faithful Concept Mapper — Infosys BRSR Principle 6 ESG Audit

This project analyzes how faithfully Infosys’ Business Responsibility and Sustainability Report (BRSR 2023–24) reflects the environmental requirements of SEBI’s BRSR Principle 6. The aim is to detect where the sustainability disclosures are accurate, where meaning may differ, and where statements may be vague or performative.
---
## Objectives:

-Extract the environmental reporting expectations from SEBI BRSR guidelines
-Extract environmental disclosure text from Infosys BRSR report
-Use AI + embeddings to map SEBI requirements to Infosys statements
-Score the faithfulness using a drift scale (0–3)
-Generate visual evidence including:
-Sankey diagram (Principle to Disclosure mapping)
-Color-coded drift dashboard

## Methodology:

Parse PDFs of SEBI guidelines and Infosys report
Use paragraph-level text extraction
Create embeddings for semantic similarity
Map SEBI environmental expectations to Infosys disclosures

## Apply drift scoring rules:
0 = faithful / exact meaning
1 = minor discrepancy
2 = moderate shift in meaning
3 = vague / unclear / marketing language

## Generate the final audit table and visualizations
    Repository Structure:
    data/
      sebi.pdf
      infosys.pdf
    notebooks/
      ARC_Technologies_Assignment.ipynb
      outputs/
      sankey.png
      faithfulness_audit.csv
      drift_dashboard.png
      README.txt or README.md

Running the Notebook:

Option A (Google Colab):
-Upload PDFs using:
-from google.colab import files
-files.upload()

Then run the notebook.

Option B (Local Jupyter):
-Install dependencies:
-pip install pandas numpy pdfplumber sentence-transformers scikit-learn plotly matplotlib
Run using:
jupyter notebook ARC_Technologies_Assignment.ipynb

## Outputs:

1. Faithfulness Audit CSV
--Includes: SEBI phrase, Infosys extracted quote, similarity score, drift score, justification, reference location
2. Sankey Diagram
--Shows how SEBI Principle 6 categories map to Infosys evidence
3. Drift Dashboard
--Highlights areas of high confidence, moderate uncertainty, weak or vague statements

##Tech & AI Concepts:
-Retrieval-Augmented Generation (RAG)
-Embeddings and semantic distance
-NLP paragraph segmentation
-Visual graph mapping
-ESG sustainability auditing

Author:
Developed by: Sushant Patil

Disclaimer:
This project is for research and evaluation purposes only. It does not represent official validation or judgment of Infosys or SEBI reporting accuracy.  
