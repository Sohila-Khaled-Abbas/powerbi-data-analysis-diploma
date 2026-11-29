# Episode 56: Multi-Source Data Integration & Modeling

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `06-Case-Studies`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 56** | Multi-Source Data Integration & Modeling | `50m 28s` | [Watch on YouTube](https://www.youtube.com/watch?v=84iOcwPOvM0) | [Download Sample Data](https://drive.google.com/drive/folders/1rwi8bxdT5l_TBkomCyZAy9uM-OxR8Nq5) |

---

## 🎯 Lesson Overview & Objectives

Advanced Case Study: Multi-Source Data Integration & Star Schema Modeling. Ingests Excel, CSV, TXT, and PDF files, unifies diverse schemas, and models an enterprise data warehouse.

**Key Skills & Concepts Covered:**
- ✅ **Integrating 4+ Distinct File Formats**
- ✅ **Surrogate Key Generation**
- ✅ **Fact Constellation & Star Schema Design**
- ✅ **Performance Optimization for Multi-Source Models**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Integration of Category (XLSX), Customer (TXT), Product (PDF), and Sales (XLSX folder)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Category Database.xlsx`** (`9.8 KB (10,076 bytes)`) — Excel practice dataset
- 📋 **`Customer Database.txt`** (`2.4 KB (2,463 bytes)`) — Text / delimited data file
- 📊 **`Multi-Source Data Integration & Modeling (Case Study).pbix`** (`9.3 MB (9,723,334 bytes)`) — Power BI Desktop solution model
- 📑 **`Product Database.pdf`** (`140.1 KB (143,443 bytes)`) — PDF source document / statement
- 📄 **`SalesDatabase/FY-2020 Sales Database.xlsx`** (`7.6 MB (7,928,908 bytes)`) — Excel practice dataset
- 📄 **`SalesDatabase/FY-2021 Sales Database.xlsx`** (`7.5 MB (7,870,959 bytes)`) — Excel practice dataset
- 📄 **`SalesDatabase/FY-2022 Sales Database.xlsx`** (`7.6 MB (7,920,441 bytes)`) — Excel practice dataset
- 📄 **`SalesDatabase/FY-2023 Sales Database.xlsx`** (`7.6 MB (7,920,804 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Multi-Source Data Integration & Modeling (Case Study).pbix](Multi-Source%20Data%20Integration%20%26%20Modeling%20%28Case%20Study%29.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `CategoryDatabase`, `CustomerDatabase`, `ProductDatabase`, `SalesDatabase`.

| Query | Saved source and applied steps |
|---|---|
| `CategoryDatabase` | Source: `Excel.Workbook` (read an Excel workbook). No additional top-level Applied Steps are saved. |
| `CustomerDatabase` | Source: `Csv.Document` (read a delimited text file). No additional top-level Applied Steps are saved. |
| `ProductDatabase` | Source: `Pdf.Tables` (read tables from a PDF). No additional top-level Applied Steps are saved. |
| `SalesDatabase` | Source: `Folder.Files` (list files in a folder). `Filtered hidden files` (`Table.SelectRows`: filter rows) -> `Added custom` (apply this saved query step) |

**Saved model relationships:** `SalesDatabase.'Product ID'` -> `ProductDatabase.'Product ID'`; `SalesDatabase.'Customer ID'` -> `CustomerDatabase.'Customer ID'`; `ProductDatabase.'Category Code'` -> `CategoryDatabase.'Category Code'`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep55-Full-Project-Multiple-Sources](../../06-Case-Studies/Ep55-Full-Project-Multiple-Sources/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep57-Inconsistent-Data-Sources ➡️](../../06-Case-Studies/Ep57-Inconsistent-Data-Sources/README.md)
