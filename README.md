# Chang_final_quarto


For my final project I used reef geometry and juvenile recruit data to tell a story of coral larval settlement in correlation to reef complexity. This data is from the MBIO 640 class I simultaneously took with Josh Madin.

## Introduction

Coral reefs are declining world wide due to rising global temperatures and other environmental stressors (Donovan et al., 2022). A critical stage in the coral life cycle is larval settlement, which also represents population bottlenecks. Following spawning, coral larvae face high mortality rates when locating suitable substrates that support settlement and metamorphosis(Turnland et al., 2025). Characteristics of these settlement habitats can influence recruitment and survival(Reichert et al., 2025), thus aiding the recovery of coral populations.

Structural reef complexity is an important component of coral reef ecosystems and is often associated with greater coral cover and biodiversity (Nugraha et al., 2020). Metrics such as rugosity and fractal dimension are dimensional measures that can be used to quantify surface and structural complexity. Underwater structures designed to mimic aspects of natural reefs could provide intel to investigate how differences in form can influence coral settlement.

In this project, I looked at four underwater sculptures with different shapes and designs following one year of deployment. The aim of this study was to determine whether rugosity and exposure were correlated to juvenile coral abundance and size across the four underwater sculptures. By evaluating these relationships, I hope to better understand how the physical complexity of artificial reef can influence coral recruitment, and inform the design of future restoration efforts.

![coral larvae](https://upload.wikimedia.org/wikipedia/commons/3/38/Coral_Larvae.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)

![coral spawn](https://upload.wikimedia.org/wikipedia/commons/1/1b/Brain_coral_spawning.jpg?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original)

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
        ├── figure-html
        │   ├── fig-animate-1.gif
        │   ├── fig-plot-exposure-1.png
        │   ├── fig-plot-exposure2-1.png
        │   ├── unnamed-chunk-10-1.png
        │   ├── unnamed-chunk-11-1.gif
        │   ├── unnamed-chunk-13-1.png
        │   ├── unnamed-chunk-14-1.png
        │   ├── unnamed-chunk-7-1.png
        │   ├── unnamed-chunk-7-2.png
        │   ├── unnamed-chunk-7-3.png
        │   └── unnamed-chunk-7-4.png
        └── libs
            ├── Proj4Leaflet-1.0.1
            │   └── proj4leaflet.js
            ├── bootstrap
            │   ├── bootstrap-917079515d91bccb85b543faf8aa8bb6.min.css
            │   ├── bootstrap-dark-315d6aab86e8574448027243d3b57604.min.css
            │   ├── bootstrap-icons.css
            │   ├── bootstrap-icons.woff
            │   └── bootstrap.min.js
            ├── clipboard
            │   └── clipboard.min.js
            ├── crosstalk-1.2.2
            │   ├── css
            │   │   └── crosstalk.min.css
            │   ├── js
            │   │   ├── crosstalk.js
            │   │   ├── crosstalk.js.map
            │   │   ├── crosstalk.min.js
            │   │   └── crosstalk.min.js.map
            │   └── scss
            │       └── crosstalk.scss
            ├── htmltools-fill-0.5.8.1
            │   └── fill.css
            ├── htmlwidgets-1.6.4
            │   └── htmlwidgets.js
            ├── jquery-3.6.0
            │   ├── jquery-3.6.0.js
            │   ├── jquery-3.6.0.min.js
            │   └── jquery-3.6.0.min.map
            ├── kePrint-0.0.1
            │   └── kePrint.js
            ├── leaflet-1.3.1
            │   ├── images
            │   │   ├── layers-2x.png
            │   │   ├── layers.png
            │   │   ├── marker-icon-2x.png
            │   │   ├── marker-icon.png
            │   │   └── marker-shadow.png
            │   ├── leaflet.css
            │   └── leaflet.js
            ├── leaflet-binding-2.2.3
            │   └── leaflet.js
            ├── leaflet-providers-3.0.0
            │   └── leaflet-providers.js
            ├── leaflet-providers-plugin-2.2.3
            │   └── leaflet-providers-plugin.js
            ├── leafletfix-1.0.0
            │   └── leafletfix.css
            ├── lightable-0.0.1
            │   └── lightable.css
            ├── plotly-binding-4.12.1
            │   └── plotly.js
            ├── plotly-htmlwidgets-css-2.25.2
            │   └── plotly-htmlwidgets.css
            ├── plotly-main-2.25.2
            │   └── plotly-latest.min.js
            ├── proj4-2.6.2
            │   └── proj4.min.js
            ├── quarto-html
            │   ├── anchor.min.js
            │   ├── popper.min.js
            │   ├── quarto-syntax-highlighting-64a204ab8560d761af7679ceaba22944.css
            │   ├── quarto-syntax-highlighting-dark-b85bc7c33db8c58e0ec93c3465666fed.css
            │   ├── quarto.js
            │   ├── tabsets
            │   │   └── tabsets.js
            │   ├── tippy.css
            │   └── tippy.umd.min.js
            ├── rstudio_leaflet-1.3.1
            │   ├── images
            │   │   └── 1px.png
            │   └── rstudio_leaflet.css
            └── typedarray-0.1
                └── typedarray.min.js
```

