# Episode 76: Away From Zero

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 76** | Away From Zero | `10m 4s` | [Watch on YouTube](https://www.youtube.com/watch?v=o2uAwvLCRmY) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1oLnk44t2QSLCh6qFQWdLrK2xlFoLx8YH/edit?usp=sharing&ouid=114716248435075749833&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

'Away From Zero' & Custom Analytical Logic Patterns. Explains IEEE floating-point arithmetic quirks, rounding strategies (Round AwayFromZero vs Round ToEven), and business rounding compliance.

**Key Skills & Concepts Covered:**
- ✅ **Number.Round with RoundingMode.AwayFromZero**
- ✅ **Banker's Rounding (RoundingMode.ToEven) vs Commercial Rounding**
- ✅ **Financial Compliance in Metric Calculations**
- ✅ **Precision & Floating-point Gotchas**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Number.Round(2.5, 0, RoundingMode.AwayFromZero) // Returns 3
Number.Round(2.5, 0, RoundingMode.ToEven)       // Returns 2 (Banker's Rounding)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Away From Zero.pbix`** (`21.6 KB (22,098 bytes)`) — Power BI Desktop solution model
- 📄 **`Away From Zero.xlsx`** (`11.0 KB (11,299 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Away From Zero.pbix](Away%20From%20Zero.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `AdvancedRounding`.

| Query | Saved source and applied steps |
|---|---|
| `AdvancedRounding` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Renamed columns` (`Table.RenameColumns`: rename columns) -> `Inserted rounding` (`Table.AddColumn`: add a column with rounded values) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep75-Missing-Fields](../../07-Power-Query-Engine-and-M-Language/Ep75-Missing-Fields/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep77-The-Logic-of-Thinking ➡️](../../07-Power-Query-Engine-and-M-Language/Ep77-The-Logic-of-Thinking/README.md)
