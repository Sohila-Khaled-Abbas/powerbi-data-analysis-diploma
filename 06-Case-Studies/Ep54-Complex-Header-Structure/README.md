# Episode 54: Complex Header Structure

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `06-Case-Studies`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 54** | Complex Header Structure | `18m 47s` | [Watch on YouTube](https://www.youtube.com/watch?v=Xb9kqBNln7A) | [Download Sample Data](https://docs.google.com/spreadsheets/d/17ta44Ce2F_jyEYoZlT1kOqm2fuG0ERee/edit?usp=sharing&ouid=107970738919672012073&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Real-World Case Study: Complex Header Structure. Deconstructs an intricate enterprise spreadsheet with 4 levels of nested headers, merged category blocks, and blank spacer rows.

**Key Skills & Concepts Covered:**
- ✅ **Deconstructing Multi-Tier Headers**
- ✅ **Transpose, Fill Down & Concatenate Strategy**
- ✅ **Filtering Blank Intermediary Rows**
- ✅ **Automating Monthly Import Templates**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
// 4-step header normalization pattern:
// 1. Transpose -> 2. Fill Down -> 3. Combine Columns -> 4. Transpose & Promote
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Complex Header Structure Case.xlsx`** (`14.5 KB (14,828 bytes)`) — Excel practice dataset
- 📊 **`Complex Header Structure.pbix`** (`28.0 KB (28,674 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Complex Header Structure.pbix](Complex%20Header%20Structure.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Complex Header Structure Case'`.

| Query | Saved source and applied steps |
|---|---|
| `'Complex Header Structure Case'` | Source: `Excel.Workbook` (read an Excel workbook). `Complex Header Structure Case_sheet` (select the workbook object or navigation result) -> `Filter null and whitespace` (apply this saved query step) -> `Removed top rows` (`Table.Skip`: skip leading rows) -> `Removed other columns` (`Table.SelectColumns`: keep selected columns) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep53-Group-By-Actual-vs-Forecast](../../06-Case-Studies/Ep53-Group-By-Actual-vs-Forecast/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep55-Full-Project-Multiple-Sources ➡️](../../06-Case-Studies/Ep55-Full-Project-Multiple-Sources/README.md)
