# data science for openwashdata

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24919703.svg)](https://doi.org/10.5281/zenodo.24919703)

A free online course of the [openwashdata community](https://openwashdata.org/). It teaches people who work with data in the water, sanitation and hygiene (WASH) sector to analyse and share their data with R, Git, GitHub and Quarto.

Course page: <https://ds4owd.github.io/website/>

This repository is the central repository of the course. It holds the course page, the citation and the licence. Each iteration has a website of its own.

## Iterations

| Iteration | Dates | Instructors | Website | Source |
|---|---|---|---|---|
| ds4owd-001 | 2023-10-31 to 2024-02-20 | Lars Schöbitz, Mian Zhong, Sophia Skorik | <https://ds4owd-001.github.io/website/> | <https://github.com/ds4owd-001/website> |
| ds4owd-002 | 2025-09-11 to 2025-12-18 | Lars Schöbitz, Adriana Clavijo Daza, Nicolò Massari | <https://ds4owd-002.github.io/website/> | <https://github.com/ds4owd-002/website> |

## Cite the course

Schöbitz, L., Zhong, M., Skorik, S., Clavijo Daza, A., & Massari, N. (2026). data science for openwashdata (v1.0.0). Zenodo. <https://doi.org/10.5281/zenodo.24919703>

This is one DOI for the course as a whole. It stays the same for all iterations and always leads to the latest version. The metadata is in `CITATION.cff`.

## Build the course page

The course page is a Quarto website with one page, `index.qmd`.

```bash
quarto render
```

A push to `main` renders the page and publishes it with GitHub Pages (`.github/workflows/publish.yml`). Nothing rendered is committed.

## Licence

The course material is available under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), see `LICENSE`.

## Funding

This course is part of the [openwashdata project](https://openwashdata.org/), supported by the [Open Research Data Program of the ETH Board](https://ethrat.ch/en/eth-domain/open-research-data/). It is developed and hosted by the [Global Health Engineering group at ETH Zurich](https://ghe.ethz.ch/).
