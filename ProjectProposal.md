# Project Proposal
## Vacant Properties in Syracuse: A Neighborhood-Level Analysis and Interactive Visualization

---

## Project Title and Summary

**Title:**  
Vacant Properties in Syracuse: A Neighborhood-Level Analysis and Interactive Visualization

**Summary:**  
This project analyzes and visualizes vacant properties in the City of Syracuse using data from the Syracuse Open Data Portal. Vacant properties impact neighborhood safety, housing stability, and economic development, yet the underlying data is often difficult for non-technical users to interpret. This project will transform raw vacant property data into clear, accessible visualizations and insights that allow residents, community organizations, and city officials to understand where vacant properties are concentrated and how vacancy varies across neighborhoods. The final deliverable will support civic awareness and data-driven decision-making.

---

## Problem Statement

Vacant properties present a persistent challenge in Syracuse, contributing to neighborhood blight, public safety concerns, and reduced property values. While the City of Syracuse maintains a Vacant Property Registry, the data is primarily available in raw tabular form and is not easily interpretable by residents or community stakeholders without technical expertise.

This project seeks to answer the following question: **Where are vacant properties concentrated in Syracuse, and how does vacancy vary across neighborhoods?** The primary stakeholders asking these questions include city residents concerned about neighborhood conditions, community organizations focused on housing and revitalization, and city officials responsible for allocating resources for enforcement and redevelopment. Understanding these patterns is critical for targeting interventions, improving transparency, and supporting equitable planning across the city.

---

## Data Sources

- **Syracuse Vacant Properties Dataset** (Syracuse Open Data Portal)  
  - Includes property addresses, neighborhood names, ZIP codes, vacancy status, Vacant Property Registry (VPR) status, owner information, and geographic coordinates.

**Data Quality and Limitations:**
- The dataset may not capture all vacant properties in Syracuse.
- Some records may contain missing or outdated values.
- Vacancy status reflects administrative records and may lag behind real-world conditions.

**External Data Sources (Optional):**
- Neighborhood boundary shapefiles for aggregation and mapping.
- Census or housing data for additional context if available.

---

## Technical Approach

The project will follow a reproducible data analysis pipeline using Python and Pandas. The dataset will be downloaded from the Syracuse Open Data Portal and cleaned to address missing values, inconsistent categorical fields, and geographic coordinate validation. Exploratory data analysis will be conducted to compute summary statistics and identify neighborhood-level patterns.

Geospatial visualization techniques will be used to map vacant properties using latitude and longitude coordinates. Aggregations by neighborhood and ZIP code will allow for comparison across different areas of the city. Visualizations will be designed to be interpretable by non-technical users.

Large Language Model (LLM) augmentation may be used to generate plain-language summaries of findings. Any LLM-generated content will be validated against computed statistics and visual outputs to ensure accuracy. Validation techniques developed in previous tasks will be applied, including cross-checking outputs against ground-truth calculations and documenting uncertainty.

---

## Deliverable Description

The final deliverable will be an **interactive dashboard** that includes a map of vacant properties across Syracuse, neighborhood-level comparisons of vacancy counts, and summary statistics that users can explore through interactive filters. A short analytical report will accompany the dashboard to explain key findings, data limitations, and civic relevance. All source code and documentation will be maintained in a public GitHub repository.

---

## Success Criteria

- Users can clearly identify neighborhoods with high concentrations of vacant properties.
- Visualizations accurately represent the underlying data.
- All findings are supported by validated analysis.
- Data limitations and uncertainty are clearly communicated.
- The dashboard functions reliably and meets stated project objectives.

---

## Timeline

- **Weeks 1–2:** Dataset review, project scoping, and proposal finalization  
- **Weeks 3–4:** Data cleaning and exploratory analysis  
- **Weeks 5–7:** Visualization and dashboard development  
- **Weeks 8–10:** Validation, testing, documentation, and final polishing  

---

## Risks and Mitigations

- **Incomplete or outdated data**  
  *Mitigation:* Clearly document limitations and avoid causal claims.

- **Overly broad project scope**  
  *Mitigation:* Focus on a small number of high-impact questions.

- **Geographic data inaccuracies**  
  *Mitigation:* Validate coordinates and perform spot checks.

- **LLM-generated inaccuracies**  
  *Mitigation:* Validate all narrative outputs against computed statistics.

---

