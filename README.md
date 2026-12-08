# Final Project - Coral Settlement and Reef Complexity

For my final project I used reef geometry and juvenile recruit data to tell a story of coral larval settlement in correlation to reef complexity. This data is from the MBIO 640 class I simultaneously took with Josh Madin.

## Background

Four sculptures had been created by an artist one year ago to test the hypothesis of coral recruitment correlating to reef complexity.
In this project, I looked at the four underwater sculptures with different shapes and designs following one year of deployment. The aim of this study was to determine whether rugosity and exposure were correlated to juvenile coral abundance and size across the four underwater sculptures. By evaluating these relationships, I hope to better understand how the physical complexity of artificial reef can influence coral recruitment, and inform the design of future restoration efforts.

#### ***Published Quarto Document***: [final_chang](https://01a256f6-811a-94be-2586-bc4142653e43.share.connect.posit.cloud/).

![coral larvae](https://upload.wikimedia.org/wikipedia/commons/3/38/Coral_Larvae.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)

![coral spawn](https://upload.wikimedia.org/wikipedia/commons/1/1b/Brain_coral_spawning.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)

## Repository Structure

```
├── OCN682_Final_Independent_Project_Fall2026.pdf
├── data
│   ├── data_dictionary_final.csv
│   ├── recruit_data.csv
│   ├── sculpture2.ply
│   ├── sculpture3_binary.ply
│   ├── sculpture4.ply
│   └── sculpture_1_model_binary.ply
├── outputs
│   ├── exposure_animate.gif
│   ├── recruit_exposure.png
│   ├── recruit_rugosity.png
│   └── recruit_size.png
└── scripts
    ├── Chang_final.html
    ├── Chang_final.qmd
    └── Chang_final_files

```
## Data Source

MBIO 640 course in Marine Biology Department with Josh Madin. 

### Data Collection:
Team members collected data on 24 October 2026 directly offshore of Moku o Loʻe, Kāneʻohe Hawaiʻi. 
**Photogrammetry**: Rapid photos were taken of each sculpture underwater and further developed in Metashape using Agisoft Software to generate 3D orthomosaics.
**Recruits**: Juvenile coral recruits were counted, measured, and located on each sculpture.

### [Data](https://github.com/OCN-682-UH/Chang_final_quarto/tree/646ef733c73c0fcd49741f25cdeb924e5621183e/Final_project/data):

* data_dictionary_final.csv
* recruit_data.csv
* sculpture_1_model_binary.ply
* sculpture2.ply
* sculpture3_binary.ply
* sculpture4.ply

## Reproducing Data

This project was created in a quarto document format in R Studio.

Packages used: 
* **tidyverse** - read_csv, select, mutate, left_join, group_by
* **habtools** - surface_area, planar_area, rugosity, height, sphericity
* **Rvcg** - vcgPlyRead, vcgVolume
* **plotly** - ggplotly()
* **gganimate** - transition_states, ease_aes, anim_save
* **here** - all the file paths
* **leaflet** - the map
* **tidygeocoder** - geo()
* **kableExtra** - kable_minimal, kable_styling
* **PNWColors** - pnw_palette()

