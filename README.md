# Systematic Literature Review: Mobile Money Security

Ce dépôt contient les données bibliographiques utilisées pour une revue systématique de la littérature (SLR) portant sur la sécurité du mobile money, des portefeuilles électroniques et des paiements mobiles.

L’objectif est de recenser les menaces, attaques, vulnérabilités, mécanismes de protection, technologies de détection et solutions proposées dans la recherche scientifique. Les thèmes abordés comprennent notamment l’authenticité et l’identité, la cryptographie, les transactions, l’anonymat, la fraude, l’usurpation d’identité, le smishing, les e-wallets, le machine learning et la blockchain.

## Contenu du dépôt

| Fichier ou dossier | Description |
|---|---|
| `final_dataset.csv` | Corpus final retenu pour la revue : 46 publications. |
| `final_dataset_before_snowballing.csv` | Corpus avant l’étape de boule de neige : 45 publications. |
| `dataset_after_screening.csv` | Publications conservées après présélection, sur la base du titre et du résumé : 388 publications. |
| `IEEE/` | Résultats initiaux et fichiers candidats provenant de IEEE Xplore. |
| `acm/` | Résultats initiaux et fichiers candidats provenant de ACM Digital Library. |
| `springer/` | Résultats initiaux et fichiers candidats provenant de SpringerLink. |
| `Sci. D/` | Résultats initiaux et fichiers candidats provenant de ScienceDirect. |

## Processus de sélection

La constitution du corpus suit la démarche générale d’une revue systématique :

1. Recherche documentaire dans plusieurs bases scientifiques.
2. Export des résultats initiaux.
3. Consolidation des publications provenant des bases IEEE Xplore, ACM, SpringerLink et ScienceDirect.
4. Suppression des doublons et présélection sur la base des titres et des résumés.
5. Sélection finale des publications pertinentes.
6. Analyse par boule de neige afin d’ajouter les travaux cités pertinents.

Le nombre de publications évolue ainsi au cours du processus :

```text
388 publications après le screening initial
  -> 45 publications avant la boule de neige
  -> 46 publications dans le corpus final
```

> Remarque : aucun script de recherche, de déduplication ou de screening n’est actuellement fourni dans le dépôt. Les fichiers CSV représentent les résultats intermédiaires et finaux de ces étapes.

## Statistiques du corpus final

Le fichier `final_dataset.csv` contient 46 publications :

- 33 conférences ;
- 12 articles de revue ;
- 1 section de livre.

Répartition par année :

| Année | Nombre de publications |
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

## Jeux de données

### Corpus final

Le fichier [`final_dataset.csv`](final_dataset.csv) contient les colonnes suivantes :

| Colonne | Description |
|---|---|
| `Key` | Identifiant unique de la référence. |
| `Item Type` | Type de publication. |
| `Publication Year` | Année de publication. |
| `Author` | Auteur ou liste d’auteurs. |
| `Title` | Titre de l’article. |
| `Publication Title` | Revue ou conférence d’origine. |
| `DOI` | Digital Object Identifier, lorsqu’il est disponible. |
| `Url` | URL de la publication. |
| `Abstract Note` | Résumé de la publication. |
| `Date` | Date de publication ou mois de publication. |
| `Language` | Langue lorsque cette information est disponible. |
| `Manual Tags` | Étiquettes manuelles, lorsqu’elles ont été ajoutées. |

### Corpus avant boule de neige

Le fichier [`final_dataset_before_snowballing.csv`](final_dataset_before_snowballing.csv) reprend la même structure que le corpus final. Il permet de mesurer les publications ajoutées lors de la phase de boule de neige.

### Publications après screening

Le fichier [`dataset_after_screening.csv`](dataset_after_screening.csv) contient les colonnes suivantes :

- `title`
- `authors`
- `abstract`
- `url`
- `year`

### Exports initiaux

Les dossiers par source contiennent deux catégories de fichiers :

- `initial_dataset_*` : résultats issus de la requête initiale ;
- `*_*.csv` : fichiers filtrés ou exportés depuis ces premiers résultats.

Les formats peuvent varier selon les informations disponibles dans chaque base bibliographique.

## Utilisation

Les données peuvent être consultées directement avec un tableur ou chargées avec Python :

```python
import pandas as pd

dataset = pd.read_csv("final_dataset.csv")
print(dataset.shape)
print(dataset[["Author", "Title", "Publication Year", "Url"]].head())
```

Pour construire une version prête à l’analyse :

```python
dataset = pd.read_csv("final_dataset.csv")
dataset = dataset.drop_duplicates(subset=["Title", "Publication Year"])
dataset.to_csv("mobile_money_security_dataset_clean.csv", index=False)
```

## Questions de recherche possibles

Exemples de questions pouvant guider l’analyse du corpus :

- Quelles menaces affectent les systèmes de mobile money ?
- Quels mécanismes d’authentification sont utilisés ?
- Quelles techniques détectent la fraude et les transactions anormales ?
- Comment la cryptographie protège-t-elle les paiements mobiles ?
- Quelles sont les principales vulnérabilités côté utilisateur, côté opérateur et côté réseau ?
- Quels moyens sont proposés pour lutter contre le phishing et le smishing ?
- Quelles limites caractérisent les solutions existantes ?
- Quelles pistes de recherche restent encore ouvertes ?

## Schémas d’analyse possibles

Pour un article de revue, les publications peuvent être classées selon plusieurs dimensions :

- année de publication ;
- base ou source bibliographique ;
- type de publication ;
- zone géographique ;
- acteur visé : utilisateur, commerçant, opérateur ou institution financière ;
- type d’attaque : fraude, malware, usurpation, phishing ou attaque interne ;
- technologie proposée : cryptographie, blockchain, biométrie, machine learning ou authentification multifacteur ;
- mode d’évaluation : analyse formelle, expérimentation, étude empirique, test de performance ou étude sur le terrain ;
- menace ou objectif de sécurité : confidentialité, intégrité, authentification, traçabilité, anonymat ou disponibilité.

## Limites

- Les informations disponibles peuvent être incomplètes selon les exports bibliographiques.
- Certains résumés sont absents ou certaines métadonnées ne sont pas normalisées.
- Le dépôt ne contient pas encore de protocole de recherche détaillé ni de rapport d’extraction.
- Les fichiers bruts ne permettent pas à eux seuls de reconstruire entièrement les chaînes de requêtes des bases.
- L’inclusion et l’exclusion des études doivent être justifiées dans le texte méthodologique de l’article.

## Structure suggérée du rapport de SLR

1. Introduction et contexte du mobile money.
2. Objectifs et questions de recherche.
3. Protocole de recherche.
4. Bases utilisées et chaînes de recherche.
5. Processus d’identification, d’élimination des doublons et de screening.
6. Critères d’inclusion et d’exclusion.
7. Extraction des données.
8. Classification des menaces et contre-mesures.
9. Synthèse des résultats.
10. Discussion des tendances, limites et travaux futurs.
11. Conclusion.

## Données personnelles et éthique

Les fichiers ne contiennent pas de données financières ou personnelles réelles. Ils contiennent uniquement des métadonnées bibliographiques et des résumés scientifiques disponibles dans les bases de recherche.