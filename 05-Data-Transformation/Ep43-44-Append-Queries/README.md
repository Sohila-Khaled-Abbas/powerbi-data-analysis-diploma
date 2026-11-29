# Episodes 43 - 44: Append (Theory)

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `05-Data-Transformation`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 43** | Append (Theory) | `10m 26s` | [Watch on YouTube](https://www.youtube.com/watch?v=TGqI6xxEO28) | Included in repo / Follow lecture |
| **Ep. 44** | Append | `27m 45s` | [Watch on YouTube](https://www.youtube.com/watch?v=kqTcg-j5bk4) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1_hWdLDXrnIIEjyUfiFntNA9LQhuJPZyi/edit?usp=sharing&ouid=107970738919672012073&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

### Part 43: Append (Theory) | Ep. 43 | Microsoft Power BI Data Analysis Diploma

Theoretical foundation of Append Queries. Explains vertical table stacking, column matching by name (case-sensitive), handling missing columns, and schema unification.

**Key Skills & Concepts Covered:**
- ✅ **Table.Combine Theory**
- ✅ **Case Sensitivity in Column Names**
- ✅ **Handling Column Position Independence**
- ✅ **Schema Drift in Appended Tables**

### Part 44: Append | Ep. 44 | Microsoft Power BI Data Analysis Diploma

Practical execution of Append Queries. Demonstrates consolidating multiple operational tables, reconciling disparate schemas, and optimizing refresh times.

**Key Skills & Concepts Covered:**
- ✅ **Appending 2 or More Tables**
- ✅ **Resolving Schema Discrepancies**
- ✅ **Disabling 'Enable Load' for Intermediate Staging Tables**
- ✅ **Verifying Combined Row Counts**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

#### Episode 43 Code Reference:

```powerquery
// Table.Combine stacks tables vertically by matching exact column names
```

#### Episode 44 Code Reference:

```powerquery
Table.Combine({Sales2021, Sales2022, Sales2023})
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Append Eps44.xlsx`** (`16.5 MB (17,342,011 bytes)`) — Excel practice dataset
- 📊 **`append.pbix`** (`4.9 MB (5,162,335 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [append.pbix](append.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `DimEmployees`, `FactSales`.

| Query | Saved source and applied steps |
|---|---|
| `DimEmployees` | Source: `Table.Combine` (append tables). `Merged Queries` (`Table.NestedJoin`: merge tables into a nested join result) -> `Expanded Employee Info` (`Table.ExpandTableColumn`: expand nested-table columns) -> `Added Custom Column` (`Table.AddColumn`: add a custom or derived column) -> `Removed Columns` (`Table.RemoveColumns`: remove columns) -> `Renamed Columns` (`Table.RenameColumns`: rename columns) -> `Replaced Value` (`Table.ReplaceValue`: replace selected values) -> `Merged Queries1` (`Table.NestedJoin`: merge tables into a nested join result) -> `Aggregated Employee Salary` (`Table.AggregateTableColumn`: aggregate values from a nested table) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) -> `Inserted Age` (`Table.AddColumn`: add a calculated age column) -> `Calculated Total Years` (`Table.TransformColumns`: transform values in selected columns) -> `Changed Type1` (`Table.TransformColumnTypes`: set column data types) -> `Reordered Columns` (`Table.ReorderColumns`: reorder columns) -> `Inserted Text After Delimiter` (`Table.AddColumn`: add a custom or derived column) -> `Reordered Columns1` (`Table.ReorderColumns`: reorder columns) -> `Renamed Columns1` (`Table.RenameColumns`: rename columns) |
| `FactSales` | Source: `Table.Combine` (append tables). `Reordered Columns` (`Table.ReorderColumns`: reorder columns) |

**Saved model relationships:** `FactSales.SalespersonPersonID` -> `DimEmployees.EmployeeID`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep42-Double-Headers-Issue](../../05-Data-Transformation/Ep42-Double-Headers-Issue/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep45-47-Merge-and-Fuzzy-Match ➡️](../../05-Data-Transformation/Ep45-47-Merge-and-Fuzzy-Match/README.md)
