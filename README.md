# Mobile Money Security: A Systematic Literature Review — Research Artifact

## 1. Overview

This repository contains the supplementary research data associated with a Systematic Literature Review (SLR) on Mobile Money security.

The review systematically investigates the security landscape of Mobile Money ecosystems, focusing on research trends, security threats, vulnerabilities, financial inclusion challenges, security countermeasures, and emerging security challenges.

This artifact provides bibliographic records retrieved from four scientific digital libraries, intermediate datasets generated during the study selection process, and the final corpus of 46 publications. Its purpose is to support research transparency, data availability, and traceability of the study selection process.

## 2. Repository Structure

```text
.
├── README.md
├── acm/
├── IEEE/
├── Sci. D/
├── springer/
├── dataset_after_screening.csv
├── final_dataset_before_snowballing.csv
└── final_dataset.csv
```

| File or directory | Description |
|---|---|
| `acm/` | Bibliographic records retrieved from the ACM Digital Library. |
| `IEEE/` | Bibliographic records retrieved from IEEE Xplore. |
| `Sci. D/` | Bibliographic records retrieved from ScienceDirect. |
| `springer/` | Bibliographic records retrieved from SpringerLink. |
| `dataset_after_screening.csv` | Dataset of 389 publications retained after title and abstract screening. |
| `final_dataset_before_snowballing.csv` | Dataset of 45 publications retained before backward snowballing. |
| `final_dataset.csv` | Final corpus of 46 publications included in the review. |

## 3. Data Collection and Study Selection

### 3.1. Data Sources

The systematic search was conducted in July 2026 across four scientific digital libraries:

- ACM Digital Library;
- IEEE Xplore;
- ScienceDirect;
- SpringerLink.

The search strategy combined Mobile Money and related financial service terminology with security-related concepts to identify publications relevant to the research scope.

A total of 6,453 bibliographic records were initially retrieved. Following preprocessing and search string verification, 2,172 records were consolidated for subsequent screening.

| Digital library | Initial records | Records after preprocessing |
|---|---:|---:|
| ACM Digital Library | 508 | 127 |
| IEEE Xplore | 1,320 | 1,242 |
| ScienceDirect | 1,077 | 618 |
| SpringerLink | 3,548 | 185 |
| **Total** | **6,453** | **2,172** |

### 3.2. Study Selection Process

The study selection process involved records identification, preprocessing, duplicate removal, title and abstract screening, full-text screening, quality assessment, and backward snowballing.

The following table summarizes the main stages of the selection process and their corresponding datasets, where available.

| Selection stage | Records | Available dataset |
|---|---:|---|
| Initial records identification | 6,453 | Database-specific directories |
| Preprocessing and search string verification | 2,172 | — |
| Title and abstract screening | 389 | `dataset_after_screening.csv` |
| Full-text screening | 51 | — |
| Quality assessment | 45 | `final_dataset_before_snowballing.csv` |
| Backward snowballing | +1 | — |
| **Final corpus** | **46** | `final_dataset.csv` |

The detailed search strategy, eligibility criteria, quality assessment criteria, and study selection methodology are described in the associated manuscript.

## 4. Dataset Description

### 4.1. Initial Bibliographic Records

The `acm/`, `IEEE/`, `Sci. D/`, and `springer/` directories contain bibliographic records retrieved from their respective digital libraries.

The metadata fields and file structures may vary depending on the export format provided by each digital library.

These records constitute the initial bibliographic data collected during the identification phase of the review.

### 4.2. Dataset After Title and Abstract Screening

The [`dataset_after_screening.csv`](dataset_after_screening.csv) file contains 389 publications retained following title and abstract screening.

| Field | Description |
|---|---|
| `title` | Publication title. |
| `authors` | Publication authors. |
| `abstract` | Publication abstract. |
| `url` | Publication URL. |
| `year` | Publication year. |

### 4.3. Dataset Before Snowballing

The [`final_dataset_before_snowballing.csv`](final_dataset_before_snowballing.csv) file contains the 45 publications retained following full-text screening and quality assessment, prior to backward snowballing.

This dataset follows the same structure as the final corpus.

### 4.4. Final Dataset

The [`final_dataset.csv`](final_dataset.csv) file contains the final corpus of 46 publications included in the systematic literature review.

| Field | Description |
|---|---|
| `Key` | Unique bibliographic record identifier. |
| `Item Type` | Publication type. |
| `Publication Year` | Year of publication. |
| `Author` | Publication authors. |
| `Title` | Publication title. |
| `Publication Title` | Journal or conference title. |
| `DOI` | Digital Object Identifier, when available. |
| `Url` | Publication URL. |
| `Abstract Note` | Publication abstract, when available. |
| `Date` | Publication date. |
| `Language` | Publication language, when available. |
| `Manual Tags` | Manually assigned bibliographic tags, when available. |

## 5. Final Corpus Statistics

The final corpus consists of 46 publications published between 2010 and 2026.

### 5.1. Publication Types

| Publication type | Count | Percentage |
|---|---:|---:|
| Conference papers | 34 | 73.9% |
| Journal articles | 12 | 26.1% |
| **Total** | **46** | **100%** |

### 5.2. Publication Year Distribution

| Year | Number of publications |
|---|---:|
| 2010 | 1 |
| 2011 | 1 |
| 2013 | 1 |
| 2016 | 4 |
| 2017 | 3 |
| 2018 | 2 |
| 2019 | 4 |
| 2020 | 3 |
| 2021 | 5 |
| 2022 | 4 |
| 2023 | 3 |
| 2024 | 5 |
| 2025 | 9 |
| 2026 | 1 |
| **Total** | **46** |

The publication count for 2026 is partial, as the systematic search was conducted in July 2026.

## 6. Artifact Usage

The datasets are provided in CSV format and can be accessed using standard spreadsheet applications or data analysis tools.

This artifact can be used to:

- Inspect the bibliographic records retrieved from the selected digital libraries.
- Examine the intermediate and final datasets.
- Compare the available stages of the study selection process.
- Verify descriptive bibliographic statistics.
- Identify the additional publication included through backward snowballing.
- Support subsequent literature reviews and research extensions.

## 7. Artifact Scope and Limitations

This repository is a data-only research artifact. It contains initial bibliographic records, intermediate datasets, and the final corpus associated with the systematic literature review.

The artifact does not include:

- Automated search and data preprocessing scripts;
- Deduplication and screening scripts;
- Individual screening decisions;
- Individual quality assessment scores;
- Data extraction and analysis files.

Consequently, the artifact supports the inspection of bibliographic records, the verification of descriptive statistics, and the traceability of the available study selection stages. However, it does not independently enable end-to-end reproduction of the complete systematic literature review.

The methodological procedures are documented in the associated manuscript.

## 8. Data Privacy and Copyright

The datasets contain bibliographic metadata and scientific abstracts collected from academic digital libraries.

No Mobile Money customer records, financial transaction data, confidential credentials, or non-public user information are included in this artifact.

Third-party bibliographic metadata and abstracts remain subject to the applicable copyright, licensing, and usage conditions of their respective publishers and digital libraries.

## 9. Citation

Researchers using this artifact are encouraged to cite the associated systematic literature review.

The complete bibliographic reference and persistent artifact identifier will be provided upon publication.
