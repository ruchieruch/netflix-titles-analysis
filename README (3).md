# Netflix Titles Analysis

This project explores what kind of content is in the Netflix catalogue: movies versus TV shows, countries, genres and ratings.

## Table of Contents
- [Business Understanding](#business-understanding)
- [Data Understanding](#data-understanding)
- [Data Preparation](#data-preparation)
- [Modeling](#modeling)
- [Evaluation](#evaluation)
- [Deployment](#deployment)

## Business Understanding
**Question:** What makes up the Netflix catalogue, and how did additions change over time?

**Why it matters:** It shows where the catalogue is concentrated.

## Data Understanding
**Source:** [Netflix titles dataset, TidyTuesday, 20 April 2021](https://github.com/rfordatascience/tidytuesday/tree/master/data/2021/2021-04-20)

**Size:** 7,787 titles and 12 columns, with dates added up to 16 January 2021

**Missing values:** director 2,389; cast 718; country 507; date added 10; rating 7

**Duplicates:** no fully duplicated rows

## Data Preparation
- Converted the date added to a date format and extracted the year
- Split titles with several countries or genres so each one is counted
- Left missing values out of the counts that need them

## Modeling
This is a descriptive analysis (counts and medians). No predictive model was built.

## Evaluation
| Content type | Titles | Share |
|---|---|---|
| Movies | 5,377 | 69.1% |
| TV shows | 2,410 | 30.9% |

| Top countries | Titles |
|---|---|
| United States | 3,297 |
| India | 990 |
| United Kingdom | 723 |
| Canada | 412 |
| France | 349 |

| Top genres | Titles |
|---|---|
| International Movies | 2,437 |
| Dramas | 2,106 |
| Comedies | 1,471 |
| International TV Shows | 1,199 |
| Documentaries | 786 |

| Year added | Titles |
|---|---|
| 2016 | 443 |
| 2017 | 1,225 |
| 2018 | 1,685 |
| 2019 | 2,153 |
| 2020 | 2,009 |

- The most common rating is TV-MA (2,863 titles)
- The median movie length is 98 minutes
- 1,608 of 2,410 TV shows (66.7%) have only one season

**Limitations:** The data is an old snapshot, not the current catalogue. It says nothing about viewing figures. A title can count under several countries or genres.

## Deployment
The findings are shared in this README.

## Author
[Your name]
