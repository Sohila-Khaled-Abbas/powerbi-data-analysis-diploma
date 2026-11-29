# Episode 65: Null vs. Blank – Full Explanation

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 65** | Null vs. Blank – Full Explanation | `16m 58s` | [Watch on YouTube](https://www.youtube.com/watch?v=wlSBLPL50rM) | Included in repo / Follow lecture |

---

## 🎯 Lesson Overview & Objectives

Engine Deep Dive: Null vs Blank. Comprehensive technical explanation of how Power Query treats 'null' (absence of value) vs blank string ("") vs DAX BLANK() in the engine.

**Key Skills & Concepts Covered:**
- ✅ **Power Query 'null' vs Empty String '""'**
- ✅ **Engine Comparison Semantics (null = null is true)**
- ✅ **DAX BLANK() vs M 'null' Interoperability**
- ✅ **Safe Null Handling Techniques**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// In M:
// null = absence of any value
// "" = text string of length 0
// To replace: Table.ReplaceValue(Source, "", null, Replacer.ReplaceValue, {"Col"})
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Null vs Blank.pbix`** (`28.1 KB (28,747 bytes)`) — Power BI Desktop solution model
- 📄 **`Test.xlsx`** (`9.2 KB (9,429 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Null vs Blank.pbix](Null%20vs%20Blank.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Esam Elsayad'`, `Sheet1`.

| Query | Saved source and applied steps |
|---|---|
| `'Esam Elsayad'` | Source: `Table.FromRows` (create a table from rows). No additional top-level Applied Steps are saved. |
| `Sheet1` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Inserted text length` (`Table.AddColumn`: add a column containing text lengths) -> `Inserted text length 1` (`Table.AddColumn`: add a column containing text lengths) -> `Inserted text length 2` (`Table.AddColumn`: add a column containing text lengths) -> `Replaced value` (`Table.ReplaceValue`: replace selected values) |

**Saved measures:** `'Text 1'` (table `'Esam Elsayad'`), `'Text 2'` (table `'Esam Elsayad'`), `'Full Text'` (table `'Esam Elsayad'`).

**Report visuals found in the PBIX package:** `cardVisual` (3 visual(s)).

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep64-Multi-Bank-PDF-Consolidation](../../06-Case-Studies/Ep64-Multi-Bank-PDF-Consolidation/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep66-Cartesian-Join ➡️](../../07-Power-Query-Engine-and-M-Language/Ep66-Cartesian-Join/README.md)
