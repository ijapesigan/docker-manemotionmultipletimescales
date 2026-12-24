
<!-- README.md is generated from .setup/readme/README.Rmd, which rProject's
docker template writes. Edit .setup/readme/description.md, scripts/cran.txt,
scripts/github.txt, or .setup/scripts/project.R instead. -->

# ijapesigan/manemotionmultipletimescales

Updated 2026-12-24 00:16:20 UTC.

<!-- badges: start -->
[![Make Project](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/make.yml/badge.svg)](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/make.yml)
[![Docker Build and Push [multi]](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/docker-build-push-multi.yml/badge.svg)](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/docker-build-push-multi.yml)
[![Non-ASCII Check](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/non-ascii-check.yml/badge.svg)](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/non-ascii-check.yml)
[![Shell Check](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/ijapesigan/docker-manemotionmultipletimescales/actions/workflows/shellcheck.yml)
<!-- badges: end -->

## Description

The image for the manuscript project
[manEmotionMultipleTimescales](https://github.com/jeksterslab/manEmotionMultipleTimescales):
built on `ijapesigan/dev` (which carries dynr), with RStudio Server,
pandoc, Quarto, TinyTeX, and rProject.

Based on `ijapesigan/dev:latest`; built for linux/amd64 and linux/arm64.
Source:
<https://github.com/ijapesigan/docker-manemotionmultipletimescales>.

## Use

RStudio Server (Docker):

``` bash
docker run --rm -ti -e PASSWORD=yourpassword -p 127.0.0.1:8787:8787 ijapesigan/manemotionmultipletimescales
```

Open `http://localhost:8787` in a web browser to launch RStudio Server
(`127.0.0.1` keeps it on this computer).

- username: rstudio
- password: yourpassword

Docker (Docker Hub or the GitHub Container Registry):

``` bash
docker run -it ijapesigan/manemotionmultipletimescales
docker run -it ghcr.io/ijapesigan/manemotionmultipletimescales
```

Apptainer:

``` bash
apptainer pull manemotionmultipletimescales.sif docker://ijapesigan/manemotionmultipletimescales
apptainer shell manemotionmultipletimescales.sif
```

## Contents

R packages from CRAN (`scripts/cran.txt`), with their dependencies:

- Models: dynr
- Figures: ggplot2, magick

## Builds

- Docker Build and Push \[multi\] (`docker-build-push-multi.yml`): after
  Make Project
- Make Project (`make.yml`): on push
- Non-ASCII Check (`non-ascii-check.yml`): after Make Project
- Shell Check (`shellcheck.yml`): after Make Project

The images are pushed to Docker Hub and the GitHub Container Registry as
`ijapesigan/manemotionmultipletimescales:latest`.
