<div align="center">
  <img src="https://raw.githubusercontent.com/InS-BioMedicine/.github/main/assets/ins-biomedicine-logo.png" alt="InS BioMedicine Logo" width="240" />

  <h1>InS BioMedicine</h1>
  <p><strong>Translational Oncology · Proteogenomics · Post-Translational Biomarker Discovery</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Focus-Translational%20Oncology-1B365D?style=flat-square" alt="Translational Oncology" />
    <img src="https://img.shields.io/badge/Platform-Phosphoproteomics%20%26%20PTMs-0D9488?style=flat-square" alt="Phosphoproteomics & PTMs" />
    <img src="https://img.shields.io/badge/Standards-REMARK%20%7C%20CPTAC%20%7C%20ClinicalTrials.gov-E05A47?style=flat-square" alt="Standards" />
  </p>
</div>

---

## Scientific Mission

**InS BioMedicine** is an independent translational biomedical research initiative dedicated to elucidating **post-translational modification (PTM) signaling networks**, **cytoskeletal intermediate filament biology**, and **precision biomarker stratification** in hard-to-treat epithelial malignancies—including pancreatic ductal adenocarcinoma (PDAC), non-small-cell lung cancer (NSCLC), and hepatobiliary cancers.

By integrating open-source human proteogenomics (**CPTAC**), pharmacogenomic drug-sensitivity atlases (**CCLE / GDSC**), and primary clinical trial registries (**ClinicalTrials.gov API v2 / PubMed / PMC**), we systematically de-risk biomarker hypotheses before prospective–retrospective validation on archived clinical trial biospecimens.

---

## Core Research Programs

| Research Pillar | Scientific Scope | Key Methods & Data Sources |
| :--- | :--- | :--- |
| **1. Keratin 8/18 Cytoskeletal Oncology** | Role of simple epithelial keratins (`KRT8` / `KRT18`) in tumor biomechanics, epithelial plasticity, apoptosis buffering, and chemoresistance. | Multi-omic survival modeling, structural PTM mapping, circulating M30/M65 translational biomarkers |
| **2. PTM Stoichiometry & Retrospective Trial Biomarkers** | Site-specific phosphorylation stoichiometry (`pKRT8-Ser431/Ser73` & `pHSPB1-Ser15/Ser82`) to stratify clinical responders in completed MEK1/2 inhibitor (`NCT01231581`, `NCT01658943`) and HSPB1-antisense (`NCT01844817` RAINIER, `NCT01829113` SPRUCE) trials. | CPTAC PDAC/LUAD phosphoproteomics, Fe-NTA-PRM-MS FFPE workflows, cold-ischemia QC modeling, REMARK / Simon–Paik–Hayes SAPs |
| **3. Open-Source Translational Pipelines** | Reproducible computational workflows auditing clinical trial metadata, resolving isoform-level phosphopeptide coordinates, and benchmarking drug-sensitivity signatures. | Python, cBioPortal REST API, ClinicalTrials.gov API v2, NCBI E-utilities / PMC BioC |

---

## Methodological & Open-Science Standards

* **Stoichiometry-First Biomarker Design:** Phosphosite abundance is normalized to parent protein expression ($\log_2[\text{phosphosite}] - \log_2[\text{total protein}]$) to eliminate neoplastic cellularity, transcriptional subtype, and total-protein confounding.
* **Pre-Analytical Rigor for Archival FFPE:** Explicit accounting for surgical cold-ischemia perturbations (e.g., *ex vivo* `pHSPB1` elevation vs. rapid `pERK1/2` dephosphorylation) and targeted mass-spectrometry stoichiometry controls.
* **Clinical Trial Evidence Governance:** Strict adherence to **Simon–Paik–Hayes** prospective–retrospective biomarker validation standards and **REMARK** reporting guidelines, prioritizing randomized placebo-controlled cohorts for formal biomarker × treatment interaction testing.

---

## Collaboration & Inquiries

We welcome academic, clinical, and translational collaborations—including biobank feasibility partnerships (**Vivli / GSK**, **SCRI**, **NCI NCTN Navigator / SWOG**), targeted FFPE mass spectrometry (PRM-MS) validation, and co-authorship on proteogenomic biomarker studies.

* **Organization:** [github.com/InS-BioMedicine](https://github.com/InS-BioMedicine)
* **Contact:** `christian.ndofusu.mayemba@umontreal.ca`

---
<div align="center">
  <sub>© 2026–2027 InS BioMedicine · Advancing Reproducible Translational Oncology</sub>
</div>
