# AksharSetu
### Bridging India’s Printed Heritage to AI-Ready Text Corpora  
*(An Indic Language Enablement Project aligned with Mission Bhashini)*

---

## 📌 Overview

**AksharSetu** is an open-source Indic OCR and corpus generation initiative designed to unlock India’s vast collections of scanned vernacular newspapers, books, and archival documents. While large volumes of Indian-language content exist in physical or scanned form, most of it remains **non-machine-readable**, limiting its use in search, analytics, and AI model development.

Aligned with the vision of **Mission Bhashini**, AksharSetu focuses on converting scanned Indic-language documents into **clean, structured, AI-ready text corpora**. These corpora can directly support downstream applications such as Natural Language Processing (NLP), language modeling, digital governance, and public information access.

---

## 🎯 Mission & Objectives

- Enable **high-accuracy OCR** for Indic scripts
- Convert scanned vernacular archives into **usable digital text**
- Support **low-resource and underrepresented Indian languages**
- Create open datasets compatible with **Bhashini / AIKosh ecosystems**
- Preserve India’s linguistic and cultural heritage

---

## 🧠 Core Capabilities

### 🔹 Indic OCR Pipeline
- Image preprocessing (deskewing, denoising, contrast normalization)
- Script and language detection
- OCR models optimized for Indic scripts and legacy fonts
- Multi-column newspaper and complex layout handling

### 🔹 Post-OCR Text Processing
- Unicode normalization for Indic scripts
- Spell correction using Indic lexicons
- Noise removal and structural cleanup

### 🔹 Corpus Builder
- Export AI-ready corpora in **TXT / JSON / CSV**
- Metadata tagging (language, source, date, region)
- Dataset structures suitable for NLP training

### 🔹 Human-in-the-Loop Validation (Optional)
- Manual correction interface
- Crowdsourcing-ready workflow inspired by *Bhasha Daan*

---

## 📂 Data Sources

| Source | Nature of Data | License / Reuse |
|------|---------------|----------------|
| National Digital Library of India (NDLI) | Scanned books & newspapers | Public / academic use |
| State & University Libraries | Archival documents | Public records |
| Newspaper Archives | Scanned news pages | Permission / fair use |
| AIKosh (future integration) | Government AI datasets | As per AIKosh license |
| Synthetic OCR Data | Generated Indic text images | Open / synthetic |

---

## 🗂️ Supported Indic Scripts (Initial Phase)

| Script | Languages |
|------|-----------|
| Devanagari | Hindi, Marathi, Maithili |
| Bengali | Bengali |
| Tamil | Tamil |
| Telugu | Telugu |
| Gujarati | Gujarati |
| Kannada | Kannada |
| Malayalam | Malayalam |
| Others | Extendable via contributions |

---

## 🛠️ Installation & Requirements

```bash
pip install opencv-python pytesseract indic-nlp-library numpy pandas pillow

---

## License
The resources in this repository are released under the Creative Commons Attribution 4.0 International License (CC-BY 4.0). This license allows for sharing and adaptation of the material, provided appropriate credit is given.



Shield: [![CC BY 4.0][cc-by-shield]][cc-by]

This work is licensed under a
[Creative Commons Attribution 4.0 International License][cc-by].

[cc-by]: http://creativecommons.org/licenses/by/4.0/
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg

[![CC BY 4.0][cc-by-image]][cc-by]


---




## Contributions

We welcome contributions to this repository. Feel free to raise issues or submit pull requests.
