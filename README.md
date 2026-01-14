# Clinical Abbreviation Expander

## Overview
Clinical notes often contain abbreviations and shorthand that introduce ambiguity and reduce the effectiveness of downstream natural language processing (NLP) tasks.

This project implements a **rule-based clinical abbreviation expansion tool** that detects common medical abbreviations in text and replaces them with their corresponding full forms. The tool is designed as a lightweight and interpretable preprocessing step for clinical NLP and research workflows.

---

## Motivation
Abbreviation normalization is a critical preprocessing step in healthcare NLP. Unexpanded or inconsistently written abbreviations can negatively impact entity extraction, information retrieval, and downstream modeling.

This project aims to:
- improve clarity and interpretability of clinical text
- reduce ambiguity in downstream NLP pipelines
- provide an explainable, rule-based preprocessing module suitable for clinical domains

---

## Project Scope
The tool supports two primary use cases:

1. **Abbreviation Lookup**  
   Users can input a single medical abbreviation and retrieve its expanded form.

2. **Text Expansion**  
   Users can input one or more clinical sentences and receive:
   - the expanded text with abbreviations replaced
   - a structured list of detected abbreviations and their expansions

---

## Approach
- Dictionary-driven abbreviation mapping using a curated CSV glossary
- Regex-based detection with word-boundary matching to avoid false replacements
- Case-insensitive detection with standardized output
- Safe in-text replacement while preserving punctuation and spacing

This rule-based approach prioritizes precision, transparency, and explainability, which are essential in clinical NLP applications.

---

## Project Structure
clinical-abbreviation-expander/
├── app.py
├── src/
│ ├── loader.py
│ ├── expander.py
│ ├── utils.py
│ └── evaluate.py
├── data/
│ ├── abbreviations.csv
│ └── test_cases.csv
├── requirements.txt
└── README.md
---

## Demo
A Streamlit-based interface allows users to:
- search for individual clinical abbreviations
- expand abbreviations directly within short clinical notes or sentences

The demo is intended for exploratory use and demonstration purposes.

---

## Evaluation
A small set of synthetic clinical test cases is included to evaluate:
- abbreviation detection accuracy
- correctness of text expansion

This evaluation focuses on validating functional behavior rather than benchmarking model performance.

---

## Future Work
- Context-aware abbreviation disambiguation
- Integration with clinical named entity recognition (NER) pipelines
- Mapping expanded terms to standardized medical vocabularies
- Support for longer clinical notes and documents

---

## Status
**Work in Progress**

This project is currently under active development.  
Additional features, evaluations, and documentation will be added soon.


