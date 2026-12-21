# Over-the-Counter Medicines for Common Ailments

**A Practical Guide to Safe Self-Care**  
By **Chaman Singh Verma** · December 2026

This repository contains the source files and compiled PDF for a practical, general-education guide to common non-prescription (over-the-counter, OTC) medicines. The book covers everyday symptoms, typical self-care options, medicine-use precautions, and signs that call for professional care.

> **Medical information notice:** This guide is for general education. It is not medical advice and does not diagnose, prescribe, or replace care from a qualified healthcare professional. Medicine availability, legal status, product strengths, and labelling vary by location. Always follow the label for the product available to you and consult a pharmacist or doctor when unsure.

## Read the guide

Open the compiled book: [`med_otc.pdf`](med_otc.pdf).

## Topics covered

The book is organised into the following subject areas:

- Pain, fever, headaches, and sleep
- Colds, sinus symptoms, cough, sore throat, allergies, and ear care
- Digestive concerns, including heartburn, diarrhoea, vomiting, motion sickness, constipation, and haemorrhoids
- Urinary, menstrual, vaginal, and contraceptive health
- Muscle and joint pain, bone health, and vitamins
- Skin concerns, cold sores and warts, hair loss, and sun care
- Eye, oral, and dental care
- First aid, smoking cessation, and home health monitoring
- Quick references, example brand names, and a glossary

See the full table of contents in the PDF. The source entry point is [`med_otc.tex`](med_otc.tex), with individual chapters in [`chapters/`](chapters/).

## Build from source

The book is written in LaTeX. A TeX distribution such as TeX Live or MacTeX with `pdflatex` installed is required.

From the repository root, run LaTeX twice to generate the contents and cross-references:

```sh
pdflatex med_otc.tex
pdflatex med_otc.tex
```

The build writes `med_otc.pdf` and auxiliary LaTeX files in the repository root. The cover artwork is stored in [`images/cover.png`](images/cover.png).

## Repository layout

```text
.
├── chapters/       LaTeX source for the book chapters and appendices
├── images/         Cover artwork
├── med_otc.tex     Main LaTeX document
└── med_otc.pdf     Compiled guide
```

## Using the guidance safely

The guide gives general adult examples for education; they are not personal dosing instructions. Read the label each time, check active ingredients to avoid accidental duplication, and do not exceed the product's stated limits. Ask a healthcare professional before using OTC medicines for a child or if pregnant or breastfeeding, living with a chronic condition, or taking other medicines. Seek care for severe, sudden, persistent, or worsening symptoms.

## Further reading

The book's further-reading section includes resources from the [NHS](https://www.nhs.uk/medicines/), [NICE](https://www.nice.org.uk/guidance/cg150), the [World Health Organization](https://iris.who.int/bitstream/handle/10665/69227/1/WHO_FCH_CAH_06.1.pdf), and the [US Food and Drug Administration](https://www.fda.gov/drugs/buying-using-medicine-safely/over-counter-medicines).

## License

No license is currently specified in this repository. All rights remain with the author unless a license is added.
