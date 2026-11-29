# Episode 77: The Logic of Thinking

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 77** | The Logic of Thinking | `9m 33s` | [Watch on YouTube](https://www.youtube.com/watch?v=XJ2KWWGTujA) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1xJ602C-K787QzdsqGdMTMuwQNKTvrJ_o/edit?usp=sharing&ouid=114716248435075749833&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

The Logic of Thinking in Power Query. Philosophical and architectural masterclass by Essam Elsayed on how expert data engineers decompose complex data problems into clean, declarative transformations.

**Key Skills & Concepts Covered:**
- ✅ **Decomposition of Complex Business Requirements**
- ✅ **Thinking in Sets and Transformations (Not Procedural Loops)**
- ✅ **Anticipating Edge Cases and Upstream Failures**
- ✅ **Senior Data Analyst Mindset**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Paradigm Shift: Think in columnar set-based operations
// rather than procedural line-by-line loops
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`The Logic of Thinking.pbix`** (`23.5 KB (24,063 bytes)`) — Power BI Desktop solution model
- 📄 **`The Logic of Thinking.xlsx`** (`10.2 KB (10,436 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [The Logic of Thinking.pbix](The%20Logic%20of%20Thinking.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `Ranking`, `Students`.

| Query | Saved source and applied steps |
|---|---|
| `Ranking` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Removed columns` (`Table.RemoveColumns`: remove columns) -> `Removed duplicates` (`Table.Distinct`: remove duplicate rows) -> `Sorted rows` (`Table.Sort`: sort rows) -> `Added rank column` (`Table.AddRankColumn`: add a ranking column) |
| `Students` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Merged queries` (`Table.NestedJoin`: merge tables into a nested join result) -> `Expanded Ranking` (`Table.ExpandTableColumn`: expand nested-table columns) -> `Sorted rows` (`Table.Sort`: sort rows) |

**Saved model relationships:** `Students.Score` -> `Ranking.Score`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep76-Away-From-Zero](../../07-Power-Query-Engine-and-M-Language/Ep76-Away-From-Zero/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep78-Worksheets-Name ➡️](../../07-Power-Query-Engine-and-M-Language/Ep78-Worksheets-Name/README.md)
