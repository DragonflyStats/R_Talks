This updated section of the presentation focuses on a curated subset of 8 goals where the R community provides significant, direct technical value. These goals are selected because their progress relies heavily on high-resolution data analysis, where R’s open-source packages are already leading the way.

---

## The "R for SDGs" Spotlight: 8 Key Goals

This subset represents the strongest intersection between R’s statistical capabilities and the UN’s global targets.

| Goal | Focus Area | Relevant R Packages & Work |
| --- | --- | --- |
| **SDG 1: No Poverty** | Economic Indicators | `wbstats` & `ipumsr`: Automating the retrieval of global census and World Bank poverty data for trend analysis. |
| **SDG 3: Good Health** | Epidemiology | `epiflows` & `outbreaks`: Modeling disease transmission and hospital resource allocation in real-time. |
| **SDG 4: Quality Ed.** | Research & Metrics | `text2sdg`: An ensemble tool used by universities to map their research outputs and curriculum to specific SDG targets. |
| **SDG 5: Gender Equality** | Social Statistics | `gender` & `sdgdetector`: Analyzing labor datasets and corporate text to detect gender bias and pay disparities. |
| **SDG 11: Sustainable Cities** | Urban Data | `osmdata` & `sf`: Integrating OpenStreetMap data to analyze urban accessibility and public transport efficiency. |
| **SDG 13: Climate Action** | Environment | `rNOMADS` & `tmap`: Visualizing atmospheric climate models and tracking local carbon footprint patterns. |
| **SDG 14: Life Below Water** | Marine Science | `raster` & `marmap`: Analyzing bathymetry and sea surface temperatures to monitor coral health and fishing zones. |
| **SDG 15: Life on Land** | Biodiversity | `SER` (Environmental Regimes) & `vegan`: Measuring ecosystem diversity and the impact of land-use changes. |

---

### Deep Dive: The R Ecosystem as a Monitoring Tool

The R community hasn't just provided tools for *doing* the work; it has built tools for *measuring* the impact.

* **`text2sdg` (The Multi-System Monitor):** This package is a prime example of the bridge between the two worlds. It allows SDG practitioners to take any text (scientific papers, policy documents, or corporate reports) and automatically identify which of the 17 goals are being addressed using multiple validated query systems.
* **`SDGdetector`:** A high-resolution tool that goes beyond broad goals to identify specific targets (e.g., Target 1.1: Eradicating extreme poverty) within large text datasets.
* **The "Data for Good" Culture:** Groups like *R-Ladies* and *DataKind* often lead sprints that use these tools to help NGOs move away from proprietary, "black box" software and toward reproducible, open-source reporting.

**Next Step:** Would you like me to draft a specific "Call to Action" slide for the end of the presentation, detailing how an SDG practitioner can start their first R project?

[R programming for the SDGs](https://www.google.com/search?q=https://www.youtube.com/watch%3Fv%3DuC96jN_F4qI)
This video provides a practical overview of how the R community and its data visualization capabilities can be leveraged to track and communicate progress on Sustainable Development Goals.

--------------


This updated slide focuses on 8 specific goals where the R community provides high-impact, direct technical solutions. A key highlight is the use of the `gfwr` package for marine science, showcasing how R bridges the gap between raw satellite data and actionable ocean policy.

---

## 8 Sustainable Development Goals Powered by R

These goals were selected because their monitoring and implementation rely on the high-resolution, reproducible data analysis that R excels at.

| Goal | Focus Area | Impact of R Programming & Key Packages |
| --- | --- | --- |
| **SDG 1: No Poverty** | Economics | **`wbstats` & `ipumsr`:** Automates retrieval of global census and World Bank poverty data, allowing researchers to model local economic shocks and wealth distribution. |
| **SDG 3: Good Health** | Epidemiology | **`epiflows` & `outbreaks`:** Used by the WHO and health ministries to model disease transmission and predict hospital resource needs during crises. |
| **SDG 4: Quality Ed.** | Metrics | **`text2sdg`:** An ensemble tool that scans millions of academic papers or curricula to identify how research aligns with specific SDG targets. |
| **SDG 5: Gender Equality** | Social Justice | **`gender` & `sdgdetector`:** Used to analyze labor datasets and corporate reporting to detect hidden pay gaps and gender-based disparities in leadership. |
| **SDG 11: Sustainable Cities** | Infrastructure | **`osmdata` & `sf`:** Pulls OpenStreetMap data to calculate urban "walkability," public transport accessibility, and green space distribution. |
| **SDG 13: Climate Action** | Environment | **`rNOMADS` & `tmap`:** Processes atmospheric climate models and satellite data to track carbon emissions and local environmental vulnerabilities. |
| **SDG 14: Life Below Water** | **Marine Science** | **`gfwr` (Global Fishing Watch):** Directly interfaces with the GFW API to track vessel movements, identify illegal fishing (IUU), and monitor fishing effort in Marine Protected Areas (MPAs). |
| **SDG 15: Life on Land** | Biodiversity | **`vegan` & `raster`:** Analyzes ecosystem diversity and tracks deforestation through satellite imagery, helping to protect terrestrial wildlife habitats. |

---

### Spotlight: R in Marine Science (`gfwr`)

The **`gfwr`** package is a game-changer for **SDG 14 (Life Below Water)**. It acts as a bridge between the Global Fishing Watch’s massive dataset and local marine researchers.

* **Vessel Tracking:** Researchers use `gfw_vessel_info()` to access history and identity for hundreds of thousands of ships.
* **Encounter Detection:** The `get_event()` function identifies "encounters" at sea, which is crucial for detecting potential transshipment—a common way illegal fishing hides its catch.
* **Reproducible Ocean Governance:** Because `gfwr` is open-source, any country—regardless of its budget for proprietary satellite software—can monitor its own waters and contribute to global transparency.

### The "Bridge" Benefit

* **For the R Community:** Working with `gfwr` and `text2sdg` gives developers a chance to work on "data for good" projects that have immediate, real-world consequences for the planet.
* **For SDG Practitioners:** Moving from manual spreadsheets to an R-based workflow (`gfwr` + `ggplot2` + `Shiny`) allows for real-time monitoring of goals that were previously updated only once every few years.

---
