# Episode 79: Transform All Columns

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 79** | Transform All Columns | `13m 43s` | [Watch on YouTube](https://www.youtube.com/watch?v=lNIszvvtH20) | [Download Sample Data](https://docs.google.com/spreadsheets/d/17x2adhYI77emsOD1O2lXztQ8JPgoqNL6/edit?usp=sharing&ouid=106512834842891247892&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Transform All Columns Dynamically using Table.TransformColumns. Shows how to trim whitespace, lowercase text, or clean numbers across every column without writing repetitive steps.

**Key Skills & Concepts Covered:**
- ✅ **Table.TransformColumns Advanced Usage**
- ✅ **List.Transform Over Table.ColumnNames**
- ✅ **Applying Bulk Cleaning Operations Across All Columns**
- ✅ **Dynamic Type Sanitization**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
ColNames = Table.ColumnNames(Source),
TransformList = List.Transform(ColNames, each {_, Text.Trim}),
CleanedTable = Table.TransformColumns(Source, TransformList)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Transform All Columns.pbix`** (`23.6 KB (24,180 bytes)`) — Power BI Desktop solution model
- 📄 **`Transform All Columns.xlsx`** (`141.9 KB (145,331 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Transform All Columns.pbix](Transform%20All%20Columns.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Employee Training'`.

| Query | Saved source and applied steps |
|---|---|
| `'Employee Training'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Cleaned text` (`Table.TransformColumns`: transform values in selected columns) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep78-Worksheets-Name](../../07-Power-Query-Engine-and-M-Language/Ep78-Worksheets-Name/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep80-Null-Coalescing-Operator ➡️](../../07-Power-Query-Engine-and-M-Language/Ep80-Null-Coalescing-Operator/README.md)
