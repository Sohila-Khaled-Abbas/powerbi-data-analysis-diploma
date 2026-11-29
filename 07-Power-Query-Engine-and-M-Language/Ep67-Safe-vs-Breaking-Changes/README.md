# Episode 67: Safe vs. Breaking Changes

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 67** | Safe vs. Breaking Changes | `25m 21s` | [Watch on YouTube](https://www.youtube.com/watch?v=g4b3S3rLQr8) | [Download Sample Data](https://drive.google.com/drive/folders/1IQYx_NGw08X73OkgYzFmhK5EsP5ONvKr) |

---

## 🎯 Lesson Overview & Objectives

Safe vs Breaking Changes in Power Query. Explains Query Folding preservation, preventing schema breakage when upstream source columns change, and writing resilient M code.

**Key Skills & Concepts Covered:**
- ✅ **Safe Transformation Steps vs Breaking Changes**
- ✅ **Maintaining Query Folding to SQL Engines**
- ✅ **Mitigating Schema Drift Impact**
- ✅ **Enterprise Pipeline Maintenance Best Practices**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Safe changes preserve Query Folding (Table.SelectRows, Table.Filter)
// Breaking changes force local engine evaluation (Table.Buffer, custom M loops)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Safe vs. Breaking Changes.pbix`** (`56.8 KB (58,206 bytes)`) — Power BI Desktop solution model
- 📄 **`Safe vs. Breaking Changes.xlsx`** (`70.8 KB (72,469 bytes)`) — Excel practice dataset
- 📑 **`Very Important Notes.pdf`** (`55.6 KB (56,960 bytes)`) — PDF source document / statement

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Safe vs. Breaking Changes.pbix](Safe%20vs.%20Breaking%20Changes.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `SalesDatabase`.

| Query | Saved source and applied steps |
|---|---|
| `SalesDatabase` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Replaced value` (`Table.ReplaceValue`: replace selected values) -> `Capitalized each word` (`Table.TransformColumns`: transform values in selected columns) |

**Report visuals found in the PBIX package:** `cardVisual`, `donutChart`, `tableEx` (3 visual(s)).

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep66-Cartesian-Join](../../07-Power-Query-Engine-and-M-Language/Ep66-Cartesian-Join/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep68-Step-Error-vs-Cell-Error ➡️](../../07-Power-Query-Engine-and-M-Language/Ep68-Step-Error-vs-Cell-Error/README.md)
