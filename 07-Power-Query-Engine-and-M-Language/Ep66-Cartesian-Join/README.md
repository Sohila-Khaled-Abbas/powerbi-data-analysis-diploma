# Episode 66: Cartesian Join

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 66** | Cartesian Join | `12m 1s` | [Watch on YouTube](https://www.youtube.com/watch?v=RFDEx47xQa0) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1sB34uqMVhycmQ1xb7NlFuTUajHVR0Zje/edit?gid=1957227644#gid=1957227644) |

---

## 🎯 Lesson Overview & Objectives

Mastering Cartesian Joins (Cross Joins). Explains when cartesian products are useful (e.g. generating complete scenario matrices) and how to avoid accidental memory crashes.

**Key Skills & Concepts Covered:**
- ✅ **Cartesian Product Concepts**
- ✅ **Table.AddColumn with Table Reference**
- ✅ **Generating Matrix Combinations (All Dates x All Products)**
- ✅ **Preventing Accidental Row Explosions**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Table.AddColumn(TableA, "Custom", each TableB),
#"Expanded" = Table.ExpandTableColumn(#"Added", "Custom", Table.ColumnNames(TableB))
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Cartesian Join.pbix`** (`27.3 KB (27,906 bytes)`) — Power BI Desktop solution model
- 📄 **`Cartesian Join.xlsx`** (`15.7 KB (16,069 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Cartesian Join.pbix](Cartesian%20Join.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `Customers`, `Month`, `ProductColor`, `ProductDatabase`, `ProductName`.

| Query | Saved source and applied steps |
|---|---|
| `Customers` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `Month` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `ProductColor` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `ProductName` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep65-Null-vs-Blank](../../07-Power-Query-Engine-and-M-Language/Ep65-Null-vs-Blank/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep67-Safe-vs-Breaking-Changes ➡️](../../07-Power-Query-Engine-and-M-Language/Ep67-Safe-vs-Breaking-Changes/README.md)
