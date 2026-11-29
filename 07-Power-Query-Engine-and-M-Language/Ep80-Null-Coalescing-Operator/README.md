# Episode 80: Null Coalescing Operator

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 80** | Null Coalescing Operator | `9m 17s` | [Watch on YouTube](https://www.youtube.com/watch?v=Tf7yCfw9TeA) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1h9TgU98uAohxtM3oss8usbNg2oL09F7z/edit?usp=sharing&ouid=106512834842891247892&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Mastering the Null Coalescing Operator (??). Teaches concise fallback logic to replace null values with default expressions in M expressions.

**Key Skills & Concepts Covered:**
- ✅ **Null Coalescing Operator (??) Syntax**
- ✅ **Chaining Fallback Defaults (a ?? b ?? c)**
- ✅ **Simplifying Nested If-Then-Else Null Checks**
- ✅ **Writing Clean, Readable M Code**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// Cleaner than: if [Discount] <> null then [Discount] else 0
[Discount] ?? 0
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Null Coalescing Operator.pbix`** (`21.6 KB (22,086 bytes)`) — Power BI Desktop solution model
- 📄 **`Null Coalescing Operator.xlsx`** (`11.6 KB (11,888 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Null Coalescing Operator.pbix](Null%20Coalescing%20Operator.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `Sheet1`.

| Query | Saved source and applied steps |
|---|---|
| `Sheet1` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Added custom` (`Table.TransformColumnTypes`: set column data types) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep79-Transform-All-Columns](../../07-Power-Query-Engine-and-M-Language/Ep79-Transform-All-Columns/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep81-Try-and-Otherwise ➡️](../../07-Power-Query-Engine-and-M-Language/Ep81-Try-and-Otherwise/README.md)
