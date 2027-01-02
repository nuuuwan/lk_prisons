# lk_prisons

![Latest Data](https://img.shields.io/badge/latest_data-2027--01--01-green)
![Last Checked](https://img.shields.io/badge/last_checked-2027--01--02-purple)

Daily statistical snapshots of Sri Lankan prisons.

## Source

Data is scraped from the daily snapshot published by the Sri Lanka Department of Prisons at [http://prisons.gov.lk/web/en/statistics-information-en/](http://prisons.gov.lk/web/en/statistics-information-en/). The snapshot is embedded on that page as a published Google Slides presentation.

## Latest Data (2027-01-01)

```json
{
  "date_str": "2027-01-01",
  "convicted_male": 10599,
  "convicted_female": 256,
  "convicted_total": 10855,
  "unconvicted_male": 21283,
  "unconvicted_female": 1432,
  "unconvicted_total": 22715,
  "total_male": 31882,
  "total_female": 1688,
  "total_total": 33570,
  "convicted_release_male": 121,
  "convicted_release_female": 3,
  "convicted_release_total": 124,
  "unconvicted_release_on_bail_male": 137,
  "unconvicted_release_on_bail_female": 2,
  "unconvicted_release_on_bail_total": 139
}
```

## Charts

All charts below describe the prison population and releases recorded on **2027-01-01**.

### Population: Convicted vs Unconvicted

How the total prison population splits between people already **convicted** of a crime and those **unconvicted** (remand prisoners awaiting trial or sentencing).

```mermaid
%%{init: {'themeVariables': {'pie1': '#E53935', 'pie2': '#FFB300'}}}%%
pie showData title Population: Convicted vs Unconvicted
    "Convicted" : 10855
    "Unconvicted" : 22715
```

### Population: Male vs Female

The gender split across the entire prison population (convicted and unconvicted combined).

```mermaid
%%{init: {'themeVariables': {'pie1': '#2196F3', 'pie2': '#EC407A'}}}%%
pie showData title Population: Male vs Female
    "Male" : 31882
    "Female" : 1688
```

### Convicted Population by Gender

The gender split among **convicted** prisoners only.

```mermaid
%%{init: {'themeVariables': {'pie1': '#2196F3', 'pie2': '#EC407A'}}}%%
pie showData title Convicted Population by Gender
    "Male" : 10599
    "Female" : 256
```

### Unconvicted Population by Gender

The gender split among **unconvicted** (remand) prisoners only.

```mermaid
%%{init: {'themeVariables': {'pie1': '#2196F3', 'pie2': '#EC407A'}}}%%
pie showData title Unconvicted Population by Gender
    "Male" : 21283
    "Female" : 1432
```

### Releases: Released vs Bail

Of the prisoners leaving custody on this day, how many were **released** after serving as convicted prisoners versus **released on bail** while still unconvicted.

```mermaid
%%{init: {'themeVariables': {'pie1': '#43A047', 'pie2': '#FFB74D'}}}%%
pie showData title Releases: Released vs Bail
    "Released (Convicted)" : 124
    "Released on Bail (Unconvicted)" : 139
```

### Convicted Releases by Gender

The gender split among convicted prisoners **released** on this day.

```mermaid
%%{init: {'themeVariables': {'pie1': '#2196F3', 'pie2': '#EC407A'}}}%%
pie showData title Convicted Releases by Gender
    "Male" : 121
    "Female" : 3
```

### Bail Releases by Gender

The gender split among unconvicted prisoners **released on bail** on this day.

```mermaid
%%{init: {'themeVariables': {'pie1': '#2196F3', 'pie2': '#EC407A'}}}%%
pie showData title Bail Releases by Gender
    "Male" : 137
    "Female" : 2
```

## History

- [2027-01-01](data/2027-01-01)
- [2026-12-31](data/2026-12-31)
- [2026-12-20](data/2026-12-20)
- [2026-12-17](data/2026-12-17)
- [2026-12-16](data/2026-12-16)
- [2026-12-12](data/2026-12-12)
- [2026-12-11](data/2026-12-11)
- [2026-12-10](data/2026-12-10)
- [2026-12-08](data/2026-12-08)
- [2026-12-07](data/2026-12-07)
- [2026-12-06](data/2026-12-06)
- [2026-12-03](data/2026-12-03)
- [2026-12-01](data/2026-12-01)
- [2026-11-28](data/2026-11-28)
- [2026-11-27](data/2026-11-27)
- [2026-11-26](data/2026-11-26)
- [2026-11-24](data/2026-11-24)
- [2026-11-22](data/2026-11-22)
- [2026-11-20](data/2026-11-20)
- [2026-11-19](data/2026-11-19)
- [2026-11-17](data/2026-11-17)
- [2026-11-14](data/2026-11-14)
- [2026-11-12](data/2026-11-12)
- [2026-11-11](data/2026-11-11)
- [2026-11-07](data/2026-11-07)
- [2026-11-05](data/2026-11-05)
- [2026-11-04](data/2026-11-04)
- [2026-11-03](data/2026-11-03)
- [2026-11-02](data/2026-11-02)
- [2026-10-31](data/2026-10-31)
- [2026-10-30](data/2026-10-30)
- [2026-10-28](data/2026-10-28)
- [2026-10-27](data/2026-10-27)
- [2026-10-25](data/2026-10-25)
- [2026-10-22](data/2026-10-22)
- [2026-10-21](data/2026-10-21)
- [2026-10-20](data/2026-10-20)
- [2026-10-15](data/2026-10-15)
- [2026-10-14](data/2026-10-14)
- [2026-10-13](data/2026-10-13)
- [2026-10-12](data/2026-10-12)
- [2026-10-11](data/2026-10-11)
- [2026-10-09](data/2026-10-09)
- [2026-10-03](data/2026-10-03)
- [2026-10-02](data/2026-10-02)
- [2026-10-01](data/2026-10-01)
- [2026-09-30](data/2026-09-30)
- [2026-09-29](data/2026-09-29)
- [2026-09-28](data/2026-09-28)
- [2026-09-26](data/2026-09-26)
- [2026-09-25](data/2026-09-25)
- [2026-09-24](data/2026-09-24)
- [2026-09-20](data/2026-09-20)
- [2026-09-17](data/2026-09-17)
- [2026-09-15](data/2026-09-15)
- [2026-09-14](data/2026-09-14)
- [2026-09-09](data/2026-09-09)
- [2026-09-08](data/2026-09-08)
- [2026-09-07](data/2026-09-07)
- [2026-09-06](data/2026-09-06)
- [2026-09-04](data/2026-09-04)
- [2026-09-03](data/2026-09-03)
- [2026-09-01](data/2026-09-01)
- [2026-08-31](data/2026-08-31)
- [2026-08-30](data/2026-08-30)
- [2026-08-29](data/2026-08-29)
- [2026-08-27](data/2026-08-27)
- [2026-08-25](data/2026-08-25)
- [2026-08-24](data/2026-08-24)
- [2026-08-23](data/2026-08-23)
- [2026-08-21](data/2026-08-21)
- [2026-08-20](data/2026-08-20)
- [2026-08-19](data/2026-08-19)
- [2026-08-18](data/2026-08-18)
- [2026-08-17](data/2026-08-17)
- [2026-08-16](data/2026-08-16)
- [2026-08-14](data/2026-08-14)
- [2026-08-13](data/2026-08-13)
- [2026-08-12](data/2026-08-12)
- [2026-08-09](data/2026-08-09)
- [2026-08-05](data/2026-08-05)
- [2026-08-03](data/2026-08-03)
- [2026-08-01](data/2026-08-01)
- [2026-07-31](data/2026-07-31)
- [2026-07-30](data/2026-07-30)
- [2026-07-24](data/2026-07-24)
- [2026-07-23](data/2026-07-23)
- [2026-07-21](data/2026-07-21)
- [2026-07-20](data/2026-07-20)
- [2026-07-19](data/2026-07-19)
- [2026-07-17](data/2026-07-17)
- [2026-07-16](data/2026-07-16)
- [2026-07-15](data/2026-07-15)
- [2026-07-14](data/2026-07-14)
- [2026-07-13](data/2026-07-13)
- [2026-07-11](data/2026-07-11)
- [2026-07-10](data/2026-07-10)
- [2026-07-08](data/2026-07-08)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
