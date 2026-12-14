# Systematic Literature Review: Mobile Money Security

This repository contains the bibliographic data used for a systematic literature review (SLR) on mobile money, electronic wallet, and mobile payment security.

The objective is to identify threats, attacks, vulnerabilities, protection mechanisms, detection technologies, and proposed solutions reported in scientific research. Relevant topics include authentication and identity, cryptography, transactions, anonymity, fraud, impersonation, smishing, e-wallets, machine learning, and blockchain.

## Repository Content

| File or folder | Description |
|---|---|
| `final_dataset.csv` | Final corpus selected for the review: 46 publications. |
| `final_dataset_before_snowballing.csv` | Corpus before the snowballing stage: 45 publications. |
| `dataset_after_screening.csv` | Publications retained after title and abstract screening: 388 publications. |
| `IEEE/` | Initial and candidate results from IEEE Xplore. |
| `acm/` | Initial and candidate results from ACM Digital Library. |
| `springer/` | Initial and candidate results from SpringerLink. |
| `Sci. D/` | Initial and candidate results from ScienceDirect. |

## Selection Process

The corpus was created following the general process of a systematic literature review:

1. Search several scientific databases.
2. Export the initial search results.
3. Consolidate publications from IEEE Xplore, ACM, SpringerLink, and ScienceDirect.
4. Remove duplicates and screen publications based on titles and abstracts.
5. Select the final set of relevant publications.
6. Perform snowballing to identify additional relevant cited work.

The number of publications changed as follows:

```text
388 publications after initial screening
  -> 45 publications before snowballing
  -> 46 publications in the final corpus
```

> Note: The repository does not currently contain scripts for searching, deduplicating, or screening publications. The CSV files represent intermediate and final outputs from these stages.

## Final Corpus Statistics

The `final_dataset.csv` file contains 46 publications:

- 33 conference papers;
- 12 journal articles;
- 1 book section.

Distribution by publication year:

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

## Datasets

### Final corpus

The [`final_dataset.csv`](final_dataset.csv) file contains the following columns:

| Column | Description |
|---|---|
| `Key` | Unique identifier for the reference. |
| `Item Type` | Type of publication. |
| `Publication Year` | Year of publication. |
| `Author` | Author or list of authors. |
| `Title` | Publication title. |
| `Publication Title` | Source journal or conference. |
| `DOI` | Digital Object Identifier, when available. |
| `Url` | Publication URL. |
| `Abstract Note` | Publication abstract. |
| `Date` | Publication date or month. |
| `Language` | Publication language, when available. |
| `Manual Tags` | Manual tags, when added. |

### Corpus before snowballing

The [`final_dataset_before_snowballing.csv`](final_dataset_before_snowballing.csv) file has the same structure as the final corpus. It can be used to identify publications added during the snowballing phase.

### Publications after screening

The [`dataset_after_screening.csv`](dataset_after_screening.csv) file contains:

- `title`
- `authors`
- `abstract`
- `url`
- `year`

### Initial exports

The source folders contain two categories of files:

- `initial_dataset_*`: results obtained from the initial queries;
- `*_*.csv`: filtered or exported files derived from the initial results.

The formats may differ according to the metadata made available by each database.

## Usage

The data can be opened in a spreadsheet application or loaded with Python:

```python
import pandas as pd

dataset = pd.read_csv("final_dataset.csv")
print(dataset.shape)
print(dataset[["Author", "Title", "Publication Year", "Url"]].head())
```

To create an analysis-ready cleaned copy:

```python
dataset = pd.read_csv("final_dataset.csv")
dataset = dataset.drop_duplicates(subset=["Title", "Publication Year"])
dataset.to_csv("mobile_money_security_dataset_clean.csv", index=False)
```

## Example Research Questions

- What threats affect mobile money systems?
- Which authentication mechanisms are used?
- Which techniques detect fraud and anomalous transactions?
- How does cryptography protect mobile payments?
- What are the principal vulnerabilities affecting users, operators, and networks?
- What methods are proposed to combat phishing and smishing?
- What limitations characterize existing solutions?
- Which research gaps remain open?

## Example Data Extraction Framework

For a review article, publications can be classified using several dimensions:

- publication year;
- bibliographic database or source;
- publication type;
- geographical region;
- target stakeholder: user, merchant, operator, or financial institution;
- attack type: fraud, malware, impersonation, phishing, or insider attack;
- proposed technology: cryptography, blockchain, biometrics, machine learning, or multifactor authentication;
- evaluation method: formal analysis, experiment, empirical study, performance test, or field study;
- security objective or threat: confidentiality, integrity, authentication, traceability, anonymity, or availability.

## Limitations

- Metadata may be incomplete across bibliographic exports.
- Some abstracts are missing and metadata formats are not fully normalized.
- The repository does not yet contain a detailed search protocol or an extraction report.
- The raw files do not, by themselves, provide a complete record of database query strings.
- Inclusion and exclusion decisions must be documented and justified in the final review methodology.

## Suggested SLR Report Structure

1. Introduction and mobile money context.
2. Review objectives and research questions.
3. Research protocol.
4. Databases and search queries.
5. Identification, deduplication, and screening process.
6. Inclusion and exclusion criteria.
7. Data extraction.
8. Classification of threats and countermeasures.
9. Results synthesis.
10. Discussion of trends, limitations, and future work.
11. Conclusion.

## Privacy and Ethics

The files contain no real financial or personal data. They contain only bibliographic metadata and scientific abstracts available through research databases.
