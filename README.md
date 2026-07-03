# ❄️ Winter Maintenance Map Series Automation (Municipal GIS Workflow)

## 🧭 Overview
This project demonstrates an enterprise-style GIS workflow for municipal winter operations. It uses ArcGIS Pro Map Series to generate dynamic, data-driven map books that automatically reflect updates made to a central geodatabase.

The system is designed to support winter road maintenance planning, operations, and reporting by ensuring maps remain consistent, up-to-date, and reproducible throughout the season.

---

## ⚙️ Problem Statement
Municipal winter operations require frequent updates to:
- Plow routes
- Priority roads
- Maintenance zones
- Service areas

Manually updating and exporting maps is time-consuming and error-prone. This project replaces manual mapping with a **data-driven, repeatable map production workflow**.

---

## 🧩 Solution
A GIS workflow built in ArcGIS Pro where:
- A single editable geodatabase serves as the source of truth
- Map Series automatically generates standardized maps by zone/ward
- Updates to data are instantly reflected in all map layouts
- Maps can be exported as a complete PDF book for operations use

---

## 🗺️ Workflow

1. Winter operations data is stored in a geodatabase
2. GIS staff update features (routes, zones, assets)
3. ArcGIS Pro Map Series dynamically renders maps per zone
4. Layout updates automatically based on edited data
5. Map book is exported to PDF for operational use

---

## 🧰 Tools & Technologies
- ArcGIS Pro
- Map Series (Data Driven Pages)
- File Geodatabase
- ArcPy (optional automation enhancement)

---

## 📊 Key Features
- Data-driven map production
- Centralized editing workflow
- Standardized cartographic outputs
- Repeatable seasonal map generation
- Reduced manual map production effort

---

## 🚀 Optional Automation Enhancement
Python (ArcPy) can be used to automate:
- Batch exporting map series pages
- Generating PDF map books
- Scheduling recurring exports

Example:
```python
import arcpy

aprx = arcpy.mp.ArcGISProject("CURRENT")
layout = aprx.listLayouts()[0]

for pageNum in range(1, layout.mapSeries.pageCount + 1):
    layout.mapSeries.currentPageNumber = pageNum
    layout.exportToPDF(f"output/winter_map_{pageNum}.pdf")

<img width="506" height="653" alt="image" src="https://github.com/user-attachments/assets/4aa5ae9b-9eca-4ff7-bc97-85a27c2a1b97" />

