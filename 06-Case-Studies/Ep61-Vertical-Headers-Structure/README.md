# Episode 61: Vertical Headers Structure

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `06-Case-Studies`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 61** | Vertical Headers Structure | `20m 37s` | [Watch on YouTube](https://www.youtube.com/watch?v=c5Ja8xUZmEY) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1iIbqiFkiWTfUcoH4nS4URRRLG7vNFNTE/edit?gid=1207873951#gid=1207873951) |

---

## 🎯 Lesson Overview & Objectives

Real-World Case Study: Vertical Headers Structure. Solves datasets where metrics and metadata are presented vertically down rows rather than across columns.

**Key Skills & Concepts Covered:**
- ✅ **Vertical to Horizontal Reshaping**
- ✅ **Record Construction from Vertical Pairs**
- ✅ **Table.FromRows and Table.FromRecords**
- ✅ **Normalizing Vertical Financial Statements**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Table.Pivot(Source, List.Distinct(Source[Attribute]), "Attribute", "Value")
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Vertical Header Structure.xlsx`** (`12.4 KB (12,699 bytes)`) — Excel practice dataset
- 📊 **`Vertical Headers Structure.pbix`** (`22.7 KB (23,224 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Vertical Headers Structure.pbix](Vertical%20Headers%20Structure.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Vertical Header Structure'`.

| Query | Saved source and applied steps |
|---|---|
| `'Vertical Header Structure'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep60-Locale-Dates-vs-Numbers](../../06-Case-Studies/Ep60-Locale-Dates-vs-Numbers/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep62-Practical-Exercise-1 ➡️](../../06-Case-Studies/Ep62-Practical-Exercise-1/README.md)
