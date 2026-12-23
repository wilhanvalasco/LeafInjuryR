<p align="center">
  <img src="man/figures/logo.png" alt="LeafInjuryR logo" width="140">
</p>

<h1 align="center">LeafInjuryR</h1>

<p align="center">
  Measure visual leaf injury from photographs,<br>
  with every pixel decision open to inspection.
</p>

<p align="center">
  <a href="https://CRAN.R-project.org/package=LeafInjuryR"><img src="https://img.shields.io/cran/v/LeafInjuryR?style=flat-square&label=CRAN&color=19A765" alt="CRAN version"></a>
  <a href="https://doi.org/10.32614/CRAN.package.LeafInjuryR"><img src="https://img.shields.io/badge/DOI-10.32614%2FCRAN.package.LeafInjuryR-1768C7?style=flat-square" alt="DOI: 10.32614/CRAN.package.LeafInjuryR"></a>
</p>

<p align="center">
  <a href="https://www.r-project.org/"><img src="https://img.shields.io/badge/R-%E2%89%A5%204.2-276DC3?style=flat-square&logo=r&logoColor=white" alt="R >= 4.2"></a>
  <a href="https://bioconductor.org/packages/EBImage/"><img src="https://img.shields.io/badge/Bioconductor-EBImage-87B13F?style=flat-square" alt="EBImage"></a>
  <a href="https://shiny.posit.co/"><img src="https://img.shields.io/badge/Shiny-app-1F65CC?style=flat-square" alt="Shiny"></a>
  <img src="https://img.shields.io/badge/license-GPL--3-44545A?style=flat-square" alt="GPL-3">
</p>

<p align="center">
  <a href="#image-acquisition-guidelines">Image guidelines</a> &nbsp;&nbsp;
  <a href="#installation">Install</a> &nbsp;&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;&nbsp;
  <a href="#the-app">The app</a> &nbsp;&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;&nbsp;
  <a href="#validation">Validation</a> &nbsp;&nbsp;
  <a href="#citation">Citation</a> &nbsp;&nbsp;
  <a href="#authors">Authors</a>
</p>

<br>

<p align="center">
  <img src="man/figures/workflow.png" alt="LeafInjuryR workflow: image, crop, leaf mask, classify, quantify, validate, report" width="100%">
</p>

<br>

## Image acquisition guidelines

Standardized image acquisition is essential for accurate leaf segmentation and reliable quantification of visual injury. Consistent photographic conditions reduce background interference, illumination artifacts and classification errors, improving reproducibility across samples.

<p align="center">
  <img src="man/figures/captura.png" alt="Recommended photographic setup for standardized leaf image acquisition" width="90%">
</p>

<p align="center">
  <sub>Recommended photographic conditions for consistent and reproducible leaf injury assessment.</sub>
</p>

<p align="center">
  <img src="man/figures/capture-cards.svg" width="100%" alt="Image acquisition guidelines. 01 Framing: keep the entire leaf visible without cropping its margins. 02 Background: uniform, matte white surface. 03 Lighting: soft, diffuse illumination without shadows or glare. 04 Camera angle: perpendicular to the leaf, about 90 degrees. 05 Sharpness: entire leaf in focus, no camera movement. 06 Leaf condition: flat, clean and dry. 07 Image quality: original resolution, no filters or colour enhancement.">
</p>

<p align="center">
  <img src="man/figures/important-acquisition.svg" width="100%" alt="Important: standardized photographic conditions minimize segmentation variability and tissue misclassification, supporting more accurate, consistent and reproducible measurements of injured leaf area.">
</p>

<br>

<p align="center">
  <img src="man/figures/features.svg" width="100%" alt="Transparent: colour thresholds and segmentation rules you can read, change and report. Reproducible: every result keeps the parameters, version and manual edits that produced it. Local: runs on your computer; no account, no cloud, no telemetry, no uploads.">
</p>

<br>

<p align="center">
  <img
    src="https://latex.codecogs.com/svg.image?\dpi{160}\text{Injury&space;(\\%)}=\frac{\text{Injured&space;pixels}}{\text{Leaf-mask&space;pixels}}\times100"
    alt="Injury (%) = (Injured pixels / Leaf-mask pixels) × 100"
    width="440">
</p>

<p align="center"><sub>Background pixels never enter the calculation.</sub></p>

<p align="center">
  <img src="man/figures/note-scope.svg" width="100%" alt="Note: LeafInjuryR measures visual colour patterns. It does not diagnose pathogens, diseases, nutrient deficiencies or phytotoxicity.">
</p>

<br>

## Installation

LeafInjuryR is available on [CRAN](https://CRAN.R-project.org/package=LeafInjuryR).
It depends on [EBImage](https://bioconductor.org/packages/EBImage/), which is
distributed through Bioconductor, so install EBImage first.

```r
# 1. EBImage, from Bioconductor
install.packages("BiocManager")
BiocManager::install("EBImage", ask = FALSE, update = FALSE)

# 2. LeafInjuryR, from CRAN
install.packages("LeafInjuryR")

# 3. Optional: packages used by the graphical interface
install.packages(c("shiny", "bslib", "DT"))
```

Then open the app:

```r
library(LeafInjuryR)
run_leafinjury_app()
```

### Development version

To use the latest changes before they reach CRAN, install from GitHub (after step 1):

```r
install.packages("remotes")
remotes::install_github("wilhanvalasco/LeafInjuryR", dependencies = NA, upgrade = "never")
```

### Windows

Restart R or RStudio before installing. If a package DLL is locked (for example `cli.dll`), close all R sessions and restart RStudio before retrying. The message `Installation paths not writeable` may refer to the system R library under `Program Files`; installing to your personal R library normally avoids administrator access. Do not select `a` to update all packages when prompted.


<br>

## Quick start

```r
library(LeafInjuryR)

file <- system.file("extdata", "leaf_example_02.jpg", package = "LeafInjuryR")

result <- analyze_leaf(file, crop = "auto", multiclass = TRUE)

result$metrics
plot(result)
```

```text
 leaf_pixels  injured_percent  chlorotic_percent  necrotic_percent
      428731            18.42              11.73              6.69
```

<sub>Illustrative output. Injured = chlorotic + necrotic.</sub>

### Six functions

| Function | What it does |
|:---|:---|
| `analyze_leaf()` | Analyse one image |
| `analyze_leaf_batch()` | Analyse a folder of images and write reports |
| `crop_leaf()` | Crop automatically or by hand |
| `segment_leaf()` | Build the leaf mask and classify tissue |
| `validate_leaf()` | Compare results with reference masks |
| `run_leafinjury_app()` | Open the local Shiny app |

<br>

## The app

The full workflow, without writing R code.

```r
run_leafinjury_app()
```

<p align="center">
  <img src="man/figures/app.png" alt="LeafInjuryR Shiny app comparing the original leaf with the processed injury map" width="90%">
</p>

<p align="center"><sub>Analysis tab: original photograph on the left, classified tissue on the right.</sub></p>

| Image | Segmentation | Analysis | Results |
|:---|:---|:---|:---|
| Import, crop, zoom, reset | Leaf mask, classification, manual correction, overlay | Single or batch, compare, progress | Table, validation, reports, export |

<br>

## How it works

```mermaid
flowchart LR
    A[RGB image] --> B[Segment]
    B --> M(["lab · hsv · exg · otsu · adaptive · kmeans"])
    M --> C[Leaf mask]
    C --> D[Classify tissue]
    D --> H[Healthy]
    D --> K[Chlorotic]
    D --> N[Necrotic]
    D --> O[Other]
    K --> R[Injury %]
    N --> R

    classDef key stroke:#1DBB73,stroke-width:2px;
    class C,R key;
```

Segmentation separates leaf from background; classification then runs
**only inside the leaf mask**.

```r
seg <- segment_leaf(image, method = "auto")
```

| Step | Methods |
|:---|:---|
| Segmentation | `auto`, `lab`, `hsv`, `exg`, `otsu`, `adaptive`, `kmeans` |
| Tissue classification | `auto`, `lab`, `relative`, `hsv`, `exgr`, `vote` |

### Manual correction

When the automatic mask is wrong, correct a region and recompute.
Corrections are stored with the analysis.

```r
img <- crop_leaf(file)
seg <- segment_leaf(img)

fix <- data.frame(
  action = "healthy",
  shape  = "rect",
  xmin = 40,  xmax = 140,
  ymin = 220, ymax = 300
)

seg_corrected <- segment_leaf(
  img,
  mode         = "manual",
  corrections  = fix,
  segmentation = seg
)

result <- analyze_leaf(img, segmentation = seg_corrected)
result$metrics
```

### Batch analysis

```r
batch <- analyze_leaf_batch(
  "folder_with_photos/",
  output_dir = "results/",
  crop       = "auto"
)
```

```text
results/
├── report.html     statistics, charts, image gallery, parameters
├── results.xlsx    results, summary, parameters
├── results.csv     analysis-ready table
├── masks/          segmentation masks
└── overlays/       processed overlays
```

### Scale calibration

Physical area is reported only when a valid scale is supplied.

```r
result <- analyze_leaf(file, pixels_per_cm = 118.4)
```

<p align="center">
  <img
    src="https://latex.codecogs.com/svg.image?\dpi{160}\text{Area&space;(cm}^{2}\text{)}=\frac{\text{Area&space;(pixels)}}{(\text{Pixels&space;per&space;cm})^{2}}"
    alt="Area (cm²) = Area (pixels) / (Pixels per cm)²"
    width="380">
</p>

<br>

## Validation

Compare the automated masks with manually drawn reference masks.

```r
validation <- validate_leaf(
  result,
  reference_leaf_mask   = "leaf_mask.png",
  reference_injury_mask = "injury_mask.png"
)

validation
```

Reported metrics: IoU, Dice, sensitivity, specificity, precision and F1.

<p align="center">
  <img src="man/figures/important-validation.svg" width="100%" alt="Important: software is not a validated method. Calibrate and validate LeafInjuryR against representative reference masks for each species, camera, background and lighting condition before using its numbers in a study.">
</p>

A suggested order for a study: acquire images, draw reference masks,
calibrate thresholds, validate, then analyse the full set.

<br>

## Reproducibility

```r
result$parameters
```

Each analysis records the package version, date, segmentation and
classification methods, thresholds, crop, scale and any manual corrections.

<br>

## Roadmap

| Version | Scope | Status |
|:---|:---|:---|
| 0.1 | Core analysis | Released |
| **0.2** | **Shiny app and reports** | **Current** |
| 0.3 | Extended validation | Planned |
| 1.0 | Stable API | Planned |
| Later | Machine learning, mobile | Exploring |

<br>

## Citation

Santos, W. V. dos, & Coutinho, W. B. G. (2026). *LeafInjuryR: Quantification of
Visual Leaf Injury Patterns from Digital Images*. R package version 0.2.2.
<https://doi.org/10.32614/CRAN.package.LeafInjuryR>

```bibtex
@Manual{LeafInjuryR,
  title  = {LeafInjuryR: Quantification of Visual Leaf Injury Patterns from Digital Images},
  author = {{dos Santos}, Wilhan Valasco and Coutinho, Walter Baida Garcia},
  year   = {2026},
  note   = {R package version 0.2.2},
  doi    = {10.32614/CRAN.package.LeafInjuryR},
  url    = {https://CRAN.R-project.org/package=LeafInjuryR}
}
```

For the version installed on your computer, run `citation("LeafInjuryR")`.

Package authors: Wilhan Valasco dos Santos (author and maintainer) and
Walter Baida Garcia Coutinho (author).

## License

GPL (>= 3)

<br>

## Authors

<br>

<div align="center">
  <img src="man/figures/author.png" alt="Wilhan Valasco dos Santos" width="230">
  <p><sub><b>D E V E L O P E R &nbsp;&nbsp;·&nbsp;&nbsp; M A I N T A I N E R</b></sub></p>
  <h1>WILHAN VALASCO DOS SANTOS</h1>
  <p><i>Agronomist and data scientist building open tools for plant science.</i></p>
  <p><sub><b>A C A D E M I C &nbsp;&nbsp; P R O F I L E</b></sub></p>
  <p>
    <img src="man/figures/academic-profile.svg" width="100%" alt="Academic profile: PhD Candidate in Biotechnology and Biodiversity (IF Goiano); Master's degree in Plant Protection (IF Goiano); Bachelor's degree in Agronomy (IF Goiano); Specialist in Data Science (FMSP); MBA in Business Management (IF Goiano)">
  </p>
  <p>
    <a href="mailto:wilhanvalasco@hotmail.com"><img src="https://img.shields.io/badge/Email-wilhanvalasco%40hotmail.com-19A765?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email: wilhanvalasco@hotmail.com"></a>
    &nbsp;
    <a href="https://wa.me/5564992862039"><img src="https://img.shields.io/badge/WhatsApp-%2B55%2064%2099286--2039-1F2933?style=for-the-badge&logo=whatsapp&logoColor=25D366" alt="WhatsApp: +55 64 99286-2039"></a>
    &nbsp;
    <a href="https://github.com/wilhanvalasco"><img src="https://img.shields.io/badge/GitHub-wilhanvalasco-1F2933?style=for-the-badge&logo=github&logoColor=white" alt="GitHub: wilhanvalasco"></a>
  </p>
</div>

<br>

<div align="center">
  <img src="man/figures/Baida.png?v=2" alt="Walter Baida Garcia Coutinho" width="230">
  <p><sub><b>A U T H O R</b></sub></p>
  <h1>WALTER BAIDA GARCIA COUTINHO</h1>
  <p><i>Author of LeafInjuryR.</i></p>
  <p><sub><b>A C A D E M I C &nbsp;&nbsp; P R O F I L E</b></sub></p>
  <p>Department of Statistics, Federal University of Viçosa (UFV)<br>Viçosa, Minas Gerais, Brazil</p>
  <p>
    <a href="mailto:walterbgc1@gmail.com"><img src="https://img.shields.io/badge/Email-walterbgc1%40gmail.com-19A765?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email: walterbgc1@gmail.com"></a>
    &nbsp;
    <a href="https://orcid.org/0000-0002-9894-6122"><img src="https://img.shields.io/badge/ORCID-0000--0002--9894--6122-1F2933?style=for-the-badge&logo=orcid&logoColor=A6CE39" alt="ORCID: 0000-0002-9894-6122"></a>
  </p>
</div>

<br>

---

<p align="center">
  <img src="man/figures/logo.png" alt="" width="36"><br>
  <sub>LeafInjuryR. Built with R, EBImage and Shiny.<br>
  Your images stay on your computer.</sub>
</p>
