# Episodes 40 - 41: UnPivot Columns

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `05-Data-Transformation`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 40** | UnPivot Columns | `21m 54s` | [Watch on YouTube](https://www.youtube.com/watch?v=Y2FpX7VS73g) | [Download Sample Data](https://docs.google.com/spreadsheets/d/19dxijDLYslNs31k91lsvSEsJW4CB6tB4/edit?usp=sharing&ouid=107970738919672012073&rtpof=true&sd=true) |
| **Ep. 41** | Pivot Columns | `10m 53s` | [Watch on YouTube](https://www.youtube.com/watch?v=SsMiqmbTLFM) | Included in repo / Follow lecture |

---

## 🎯 Lesson Overview & Objectives

### Part 40: UnPivot Columns | Ep. 40 | Microsoft Power BI Data Analysis Diploma

Unpivoting Columns: The most critical transformation in Power Query. Explains transforming horizontal summary reports (matrix headers) into normalized vertical datasets.

**Key Skills & Concepts Covered:**
- ✅ **Table.UnpivotOtherColumns Best Practice**
- ✅ **Unpivot Selected Columns vs Unpivot Other Columns**
- ✅ **Handling Dynamic New Columns (Schema Resiliency)**
- ✅ **Normalizing Cross-Tabular Reports**

### Part 41: Pivot Columns | Ep. 41 | Microsoft Power BI Data Analysis Diploma

Pivoting Columns in Power Query. Demonstrates turning unique row values into column headers and aggregating intersecting numeric metrics.

**Key Skills & Concepts Covered:**
- ✅ **Table.Pivot Function**
- ✅ **Aggregating Metrics (Sum, Count, Average, Don't Aggregate)**
- ✅ **Matrix Construction in ETL**
- ✅ **Solving Pivoting Errors with Duplicate Keys**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

#### Episode 40 Code Reference:

```powerquery
Table.UnpivotOtherColumns(Source, {"CategoryID", "CategoryName"}, "Month", "SalesValue")
```

#### Episode 41 Code Reference:

```powerquery
Table.Pivot(Source, List.Distinct(Source[Metric]), "Metric", "Value", List.Sum)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Unpivot & Pivot Columns.xlsx`** (`31.1 KB (31,842 bytes)`) — Excel practice dataset
- 📊 **`unpivot.pbix`** (`100.1 KB (102,480 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [unpivot.pbix](unpivot.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Double Headers'`, `'Financial Performance 2021 - 2023 (Unpivot  & Pivot)'`, `'Pivot Intro'`, `'Unpivot Intro'`.

| Query | Saved source and applied steps |
|---|---|
| `'Double Headers'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `'Financial Performance 2021 - 2023 (Unpivot  & Pivot)'` | Source: `Excel.Workbook` (read an Excel workbook). `Unpivot  & Pivot_sheet` (select the workbook object or navigation result) -> `Filter null and whitespace` (apply this saved query step) -> `Removed top rows` (`Table.Skip`: skip leading rows) |
| `'Pivot Intro'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `'Unpivot Intro'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |

**Saved model relationships:** `'Double Headers'.'Customer Category'` -> `'Pivot Intro'.'Customer Category'`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧪 Independent Practice: Round-Trip Reshaping

This self-contained example is an independent extension for testing the concept:

~~~powerquery
let
    Source = #table(
        type table [Region = text, Product = text, Jan = number, Feb = number, Mar = number],
        {
            {"North", "A", 10, 12, 15},
            {"South", "A", 8, 9, 11},
            {"North", "B", 7, 6, 10}
        }
    ),
    LongFormat = Table.UnpivotOtherColumns(
        Source, {"Region", "Product"}, "Month", "Sales"
    ),
    PivotedAgain = Table.Pivot(
        LongFormat, List.Distinct(LongFormat[Month]),
        "Month", "Sales", List.Sum
    )
in
    LongFormat
~~~

To inspect the round-trip result, change the final line from `LongFormat` to `PivotedAgain`.

**Experiments:** explain why Region and Product remain identifiers; reconcile the long-format row count; pivot back and compare values; then add a duplicate Region–Product–Month record and observe why the aggregation function matters.

**Acceptance criteria:** the long result contains one row per original identifier/month combination; pivoted values reconcile when keys are unique. With duplicates, choose and document an aggregation that matches the business meaning.

## 🧭 Navigation

[⬅️ Previous: Ep39-Invoke-Custom-Function](../../05-Data-Transformation/Ep39-Invoke-Custom-Function/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep42-Double-Headers-Issue ➡️](../../05-Data-Transformation/Ep42-Double-Headers-Issue/README.md)
