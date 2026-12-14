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

- 34 conference papers;
- 12 journal articles;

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

## Privacy and Ethics

The files contain no real financial or personal data. They contain only bibliographic metadata and scientific abstracts available through research databases.
