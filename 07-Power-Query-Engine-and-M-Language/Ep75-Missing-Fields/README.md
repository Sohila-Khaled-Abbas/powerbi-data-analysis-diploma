# Episode 75: Missing Fields

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 75** | Missing Fields | `11m 35s` | [Watch on YouTube](https://www.youtube.com/watch?v=Yc8WkhRb60U) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1Mbg4Q5f3dsaGUzJk_yv-7gWaFcSp469J/edit?usp=sharing&ouid=114716248435075749833&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Handling Missing Fields dynamically with MissingField enumeration. Prevents pipeline failure when optional fields are absent in incoming payloads.

**Key Skills & Concepts Covered:**
- ✅ **MissingField.Error vs MissingField.Ignore vs MissingField.UseNull**
- ✅ **Dynamic Record Field Extraction**
- ✅ **Handling Schema Evolution Without Pipeline Failure**
- ✅ **Resilient API & JSON Ingestion**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Record.FieldOrDefault(rec, "OptionalField", null),
Table.SelectColumns(Source, {"ColA", "ColB"}, MissingField.Ignore)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Missing Fields.pbix`** (`24.3 KB (24,840 bytes)`) — Power BI Desktop solution model
- 📄 **`Missing Fields.xlsx`** (`9.5 KB (9,702 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Missing Fields.pbix](Missing%20Fields.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `Sheet1`.

| Query | Saved source and applied steps |
|---|---|
| `Sheet1` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Replaced value` (`Table.ReplaceValue`: replace selected values) -> `Changed column type 1` (`Table.TransformColumnTypes`: set column data types) -> `Added custom` (`Table.AddColumn`: add a custom or derived column) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep74-Frequency-vs-Sequence-Analysis](../../07-Power-Query-Engine-and-M-Language/Ep74-Frequency-vs-Sequence-Analysis/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep76-Away-From-Zero ➡️](../../07-Power-Query-Engine-and-M-Language/Ep76-Away-From-Zero/README.md)
