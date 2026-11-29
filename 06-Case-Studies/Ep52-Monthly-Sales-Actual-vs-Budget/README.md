# Episode 52: Monthly Sales (Actual vs Budget)

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `06-Case-Studies`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 52** | Monthly Sales (Actual vs Budget) | `18m 55s` | [Watch on YouTube](https://www.youtube.com/watch?v=OEgMul_XKYE) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1J-teTbS6_LaW1sSmQp16R_eqr7kzJ4Vy/edit?usp=sharing&ouid=107970738919672012073&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Real-World Case Study: Monthly Sales (Actual vs Budget). Models disparate operational actuals and financial budget spreadsheets with different granularities into a clean Star Schema.

**Key Skills & Concepts Covered:**
- ✅ **Reconciling Different Granularities (Daily vs Monthly)**
- ✅ **Star Schema Design Principles**
- ✅ **Shared Dimension Modeling**
- ✅ **Actual vs Budget Variance Analysis**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Creating shared Calendar & Product dimensions to bridge daily Actuals with monthly Budget
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Monthly Sales (Actual vs Budget).pbix`** (`29.8 KB (30,467 bytes)`) — Power BI Desktop solution model
- 📄 **`Monthly Sales (Actual vs Budget).xlsx`** (`35.5 KB (36,372 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Monthly Sales (Actual vs Budget).pbix](Monthly%20Sales%20%28Actual%20vs%20Budget%29.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Monthly Sales'`.

| Query | Saved source and applied steps |
|---|---|
| `'Monthly Sales'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep51-Fragmented-Duplicate-and-Merge](../../06-Case-Studies/Ep51-Fragmented-Duplicate-and-Merge/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep53-Group-By-Actual-vs-Forecast ➡️](../../06-Case-Studies/Ep53-Group-By-Actual-vs-Forecast/README.md)
