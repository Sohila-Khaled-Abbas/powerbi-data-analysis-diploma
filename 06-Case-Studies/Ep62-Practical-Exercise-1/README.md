# Episode 62: Practical Exercise - 1

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `06-Case-Studies`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 62** | Practical Exercise - 1 | `26m 57s` | [Watch on YouTube](https://www.youtube.com/watch?v=jOLBJzYwJwE) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1k9pSAlnSyuzpnzjPhIltIESvra7prpnz/edit?gid=588290396#gid=588290396) |

---

## 🎯 Lesson Overview & Objectives

Practical Hands-on Exercise 1. Comprehensive practical assignment testing data cleaning, unpivoting, custom column calculations, and data type validation.

**Key Skills & Concepts Covered:**
- ✅ **Practical Problem Solving Under Constraints**
- ✅ **Data Cleaning Workflow Execution**
- ✅ **Self-Assessment of Transformation Logic**
- ✅ **Verifying Model Integrity**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Practical Assignment 1 Solution Steps
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Practical Exercise (1).pbix`** (`29.8 KB (30,528 bytes)`) — Power BI Desktop solution model
- 📄 **`Practical Exercise -1 30Aug26.xlsx`** (`15.2 KB (15,572 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Practical Exercise (1).pbix](Practical%20Exercise%20%281%29.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `Data`.

| Query | Saved source and applied steps |
|---|---|
| `Data` | Source: `Excel.Workbook` (read an Excel workbook). `Sheet1_sheet` (select the workbook object or navigation result) -> `Filter null and whitespace` (apply this saved query step) -> `Removed bottom rows` (`Table.RemoveLastN`: remove trailing rows) -> `Removed top rows` (`Table.Skip`: skip leading rows) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep61-Vertical-Headers-Structure](../../06-Case-Studies/Ep61-Vertical-Headers-Structure/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep63-Practical-Exercise-2 ➡️](../../06-Case-Studies/Ep63-Practical-Exercise-2/README.md)
