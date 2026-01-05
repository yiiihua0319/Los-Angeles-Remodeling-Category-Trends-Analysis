# Los Angeles Remodeling Category Trends Analysis

This project analyzes building permit data from the City of Los Angeles to identify long-term trends in remodeling activities across different project types.

## Project Overview

This dashboard examines remodeling activity in Los Angeles from **2013 through May 19, 2023**.  
Because permit records for 2023 only cover the first part of the year, values shown for 2023 are **incomplete and should be interpreted with caution**, especially when compared with full prior years.

By categorizing permits into major remodeling categories, the analysis focuses on:

- Time trends in remodeling activity  
- Geographic distribution across Los Angeles neighborhoods  
- Income-level patterns using AMI-based census data  
- Differences between permit volume and total investment value  

The goal is to help **real estate investors, agents, and policymakers** identify remodeling hot spots and better understand structural patterns in the housing and renovation market.

## Tech Stack

- Python  
- Streamlit (interactive dashboard)  
- Pandas / NumPy  
- Snowflake Snowpark  
- Altair and Streamlit built-in visualizations  

## Dashboard Components

### 1. Annual Permits by Project Type

<img width="675" height="222" alt="Annual Permits by Project Type" src="https://github.com/user-attachments/assets/fc3cf7f6-454a-4b79-a4bd-07e06e1081f0" />

### Overview of the Graph

This figure displays the yearly number of building permits from **2013 to 2023** for each remodeling project type, including Residential Remodel, Additions / Accessory Structures, Commercial / Tenant Improvement, Solar / Energy Upgrades, and others.

> **Note:** Permit data for **2023** only covers records up to **May 19, 2023**, so values for that year are incomplete and should be interpreted with caution.

### Key Insights

- **Residential Remodel dominates permit volume.**  
  Residential remodeling consistently accounts for the largest share of permits, far exceeding other categories. Activity peaks around **2018–2019** before showing a modest decline.

- **COVID-19 caused a sharp market contraction in 2020.**  
  Permit counts dropped significantly across almost all project types, with the steepest decline observed in Residential Remodel.

- **Strong rebound in 2021–2022.**  
  Permit activity recovers quickly after the pandemic, suggesting a surge in delayed or newly triggered home improvement demand.


---

### 2. Geographical Distribution of Remodeling Projects

<img width="690" height="411" alt="Geographical Distribution of Remodeling Projects" src="https://github.com/user-attachments/assets/0a4a9c3d-d2e8-4b60-a2e1-1bd94e4e0f91" />

### Overview of the Graph

This interactive map displays the geographical distribution of remodeling permits across Los Angeles. Each dot represents a permit location. Using the dropdown menu, users can filter by project type (e.g., Residential Remodel, Solar / Energy Upgrades, Structural Repairs, Commercial / Tenant Improvement) to explore where different categories are concentrated.

### Key Insights

- **Remodeling activity is unevenly distributed.**  
  Most permits cluster in **central Los Angeles, West LA, and the South Bay corridor**, which are characterized by older housing stock, higher density, and more active real estate markets.

- **Residential Remodel is city-wide.**  
  Residential remodeling appears across nearly all neighborhoods, indicating broad homeowner demand and frequent interior upgrades throughout the city.

- **Solar/Energy upgrades and Additions/ADUs favor suburban areas.**  
  These permits are more common in lower-density, single-family neighborhoods (e.g., the Valley and South Bay), where larger lot sizes and roof space make such projects more feasible.

- **Commercial and repair-oriented projects are more localized.**  
  Commercial / Tenant Improvements concentrate in business districts such as **Downtown, Hollywood, and Glendale**, while structural and water-damage repairs are more prevalent in older residential areas in central and southern Los Angeles.

---

### 3. Distribution of Remodeling Projects by Income Category

<img width="660" height="290" alt="Distribution by Income Category" src="https://github.com/user-attachments/assets/ae4f802c-c36a-4643-89ba-1eadd9f6686b" />

### Overview of the Graph

This chart shows, for each **Project Type**, how many remodeling permits were filed across different income categories.  
To make the income hierarchy more intuitive, the original AMI income categories were mapped into numeric levels, where **lower numbers represent higher income levels**.

| Original AMI Category        | Level   | Meaning               |
|-----------------------------|---------|-----------------------|
| Above Moderate Income        | Level 1 | Highest income        |
| Moderate Income              | Level 2 | Upper-middle income   |
| Low Income                   | Level 3 | Lower-middle income   |
| Very Low Income              | Level 4 | Low income            |
| Extremely Low Income         | Level 5 | Very low income       |
| Acutely Low Income           | Level 6 | Lowest income         |

---

### Key Insights

- **Most project types concentrate in Level 1 and Levels 3–4.**  
  Remodeling activity is most common among higher-income households (Level 1) and lower-middle to low-income areas (Levels 3–4).

- **A clear “dual-peak” pattern emerges across categories:**  
  - Higher-income households are more likely to invest in discretionary home upgrades and improvements.  
  - Lower-income areas tend to file permits for essential repairs or maintenance related to aging housing stock.

- **Level 6 (lowest income) is nearly absent across all project types.**  
  This likely reflects structural constraints in the most disadvantaged areas, including:  
  - A higher proportion of renters, who are less likely to apply for permits  
  - Limited financial resources for renovation projects  
  - Insufficient policy support or renovation subsidies

- **Income distribution patterns are consistent across project types.**  
  Whether the project is Residential Remodel, Equipment Installation, or Water Damage Repair, the overall income-level distribution looks similar.  
  This suggests that **income tier has a stable and systematic relationship with remodeling activity**, regardless of project category.

---

### 4. Total Investment by Project Type

<img width="489" height="184" alt="Total Investment by Project Type" src="https://github.com/user-attachments/assets/ddd2465e-644e-4775-afc2-446f87c824f0" />

### Overview of the Graph

This bar chart shows the **total permit valuation (VALUATION)** aggregated by project type and sorted from highest to lowest.  
Each bar represents the total dollar amount invested in that remodeling category over the entire study period.

---

### Key Insights

- **Residential projects dominate total investment.**  
  *Residential Remodel* accounts for the largest share of total valuation, confirming that most capital in the Los Angeles remodeling market flows into owner-occupied housing upgrades.

- **“Other” and major building work form the next largest investment buckets.**  
  Categories such as *Other* and *Building Construction / Additions* also show very high total valuations.  
  This reflects the presence of large, capital-intensive projects, including major additions, ADUs, and extensive structural modifications.

- **Specialized categories are smaller but still meaningful.**  
  Project types such as *Commercial / Tenant Improvement*, *Safety Upgrades*, *Solar / Energy Upgrades*, *Structural Upgrades / Repairs*, and *Water Damage Repair* contribute significantly less in total dollars, forming a long tail of more specialized but important activities.

- **Permit count does not equal investment size.**  
  Some categories appear frequently in time-series charts but contribute less to total valuation because individual projects are relatively small.  
  Conversely, a smaller number of large structural or building projects can account for a disproportionately large share of total investment.


---

### 5. Annual Growth in Remodeling by Project Type

<img width="501" height="174" alt="Annual Growth by Project Type" src="https://github.com/user-attachments/assets/f1ed3666-a2ae-4432-9793-ec944e81f435" />

### Overview of the Graph

This stacked bar chart shows the **year-over-year change** in permit counts for each remodeling project type.  
For every year and project type, **YEARLY_GROWTH** is calculated as:

> permits in the current year − permits in the previous year

Positive bars indicate growth compared with the prior year, while negative bars indicate a decline.

---

### Key Insights

- **Steady but modest growth before COVID-19 (2014–2019).**  
  Most bars during this period are slightly above zero, indicating that permit activity across most project types was growing gradually and consistently rather than experiencing sharp spikes.

- **2020: broad contraction across all categories.**  
  In 2020, the stacked bars drop sharply below zero. Nearly every project type shows negative growth, with *Residential Remodel* contributing the largest decline.  
  This reflects the sudden slowdown in permitting activity at the onset of the COVID-19 pandemic.

- **2021–2022: strong rebound.**  
  In 2021 and 2022, growth turns positive again, especially for residential-related project types.  
  This pattern suggests a “catch-up” effect, as projects postponed during 2020 resumed once restrictions eased and households adjusted to spending more time at home.

- **2023: apparent signs of cooling.**  
  The bar for 2023 turns negative again, although the decline is much smaller than in 2020.  
  This apparent slowdown is influenced in part by **partial-year data**, as 2023 permit records only extend through May 19. As a result, the decline should be interpreted cautiously rather than as a definitive market downturn.

---

## Key Insights

- Residential remodeling dominates both permit volume and total investment.  
- The COVID-19 period corresponds to a sharp contraction in 2020, followed by a strong rebound in 2021–2022.  
- Remodeling activity clusters in older and higher-density neighborhoods.  
- Income-level distributions show consistent patterns across project types, suggesting a stable relationship between income tier and remodeling activity.
