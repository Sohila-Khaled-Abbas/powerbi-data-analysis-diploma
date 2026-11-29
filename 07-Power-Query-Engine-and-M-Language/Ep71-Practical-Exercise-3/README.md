# Episode 71: Practical Exercise - 3

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 71** | Practical Exercise - 3 | `46m 57s` | [Watch on YouTube](https://www.youtube.com/watch?v=c9XF4QnYAY4) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1BGjNardWbcEpFkZerwt_hH6K9RW4m1TM/edit?usp=sharing&ouid=114716248435075749833&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Practical Hands-on Exercise 3: Advanced M-Code Challenge. Comprehensive programming challenge testing direct M-code manipulation without relying on GUI buttons.

**Key Skills & Concepts Covered:**
- ✅ **Writing Direct M Code in Advanced Editor**
- ✅ **Custom Data Manipulation Without GUI**
- ✅ **Refactoring Complex Queries**
- ✅ **Mastering Advanced M Constructs**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Direct M Code Solution
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Ep. 71.xlsx`** (`9.8 KB (10,002 bytes)`) — Excel practice dataset
- 📊 **`Practical Exercise - 3.pbix`** (`33.3 KB (34,095 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Practical Exercise - 3.pbix](Practical%20Exercise%20-%203.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `OrdersTable`.

| Query | Saved source and applied steps |
|---|---|
| `OrdersTable` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Removed columns` (`Table.RemoveColumns`: remove columns) -> `Removed blank rows` (`Table.SelectRows`: filter rows) -> `Trimmed text` (`Table.TransformColumns`: transform values in selected columns) -> `Marked key columns` (`Table.AddKey`: declare key columns) -> `Merged columns` (`Table.CombineColumns`: combine columns) -> `Renamed columns` (`Table.RenameColumns`: rename columns) -> `Capitalized each word` (`Table.TransformColumns`: transform values in selected columns) -> `Lowercased text` (`Table.TransformColumns`: transform values in selected columns) -> `Split column by delimiter` (`Table.SplitColumn`: split a column) -> `Replaced value` (`Table.ReplaceValue`: replace selected values) -> `Lowercased text 1` (`Table.TransformColumns`: transform values in selected columns) -> `Merged queries` (`Table.NestedJoin`: merge tables into a nested join result) -> `Expanded Cat_Helper` (`Table.ExpandTableColumn`: expand nested-table columns) -> `Reordered columns` (`Table.ReorderColumns`: reorder columns) -> `Removed columns 1` (`Table.RemoveColumns`: remove columns) -> `Replaced value 1` (`Table.ReplaceValue`: replace selected values) -> `Split column by delimiter 1` (`Table.SplitColumn`: split a column) -> `Lowercased text 2` (`Table.TransformColumns`: transform values in selected columns) -> `Merged queries 1` (`Table.NestedJoin`: merge tables into a nested join result) -> `Expanded Country_Helper` (`Table.ExpandTableColumn`: expand nested-table columns) -> `Reordered columns 1` (`Table.ReorderColumns`: reorder columns) -> `Removed columns 2` (`Table.RemoveColumns`: remove columns) -> `Changed column type with locale` (`Table.TransformColumnTypes`: set types using a specified locale) -> `Changed column type with locale 1` (`Table.TransformColumnTypes`: set types using a specified locale) -> `Replaced value 2` (`Table.ReplaceValue`: replace selected values) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Replaced errors` (`Table.ReplaceErrorValues`: replace selected errors) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep69-70-M-Language-Fundamentals](../../07-Power-Query-Engine-and-M-Language/Ep69-70-M-Language-Fundamentals/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep72-Helper-Queries ➡️](../../07-Power-Query-Engine-and-M-Language/Ep72-Helper-Queries/README.md)
