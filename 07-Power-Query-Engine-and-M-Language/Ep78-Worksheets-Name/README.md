# Episode 78: Worksheets Name

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 78** | Worksheets Name | `11m 46s` | [Watch on YouTube](https://www.youtube.com/watch?v=uyA9C7m0UYY) | [Download Sample Data](https://drive.google.com/drive/folders/1Z7sVUu5XuWCWP-gEJujWYs8q7GYHd5sa?usp=sharing) |

---

## 🎯 Lesson Overview & Objectives

Dynamic Excel Worksheets Extraction. Demonstrates dynamically discovering sheet names in an Excel file, filtering out archive or hidden sheets, and consolidating all target sheets automatically.

**Key Skills & Concepts Covered:**
- ✅ **Filtering Excel.Workbook Schema Dynamically**
- ✅ **Selecting Sheets with Dynamic Pattern Matching**
- ✅ **Consolidating Sheets with Divergent Structures**
- ✅ **Automating Monthly Workbook Reports**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Source = Excel.Workbook(File.Contents("data.xlsx")),
ValidSheets = Table.SelectRows(Source, each [Kind] = "Sheet" and not Text.StartsWith([Item], "Old_")),
Combined = Table.Combine(ValidSheets[Data])
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`HRDatabase.xlsx`** (`14.6 KB (14,971 bytes)`) — Excel practice dataset
- 📄 **`HRDatabase2.xlsx`** (`9.2 KB (9,468 bytes)`) — Excel practice dataset
- 📊 **`Worksheet Names.pbix`** (`89.5 KB (91,615 bytes)`) — Power BI Desktop solution model
- 📄 **`Employees Datebase/Administration.xlsx`** (`14.6 KB (14,990 bytes)`) — Excel practice dataset
- 📄 **`Employees Datebase/Business Development.xlsx`** (`15.9 KB (16,312 bytes)`) — Excel practice dataset
- 📄 **`Employees Datebase/Customer Service.xlsx`** (`17.0 KB (17,452 bytes)`) — Excel practice dataset
- 📄 **`Employees Datebase/Finance.xlsx`** (`17.8 KB (18,224 bytes)`) — Excel practice dataset
- 📄 **`Employees Datebase/Human Resources.xlsx`** (`15.9 KB (16,322 bytes)`) — Excel practice dataset
- 📄 **`Employees Datebase/IT.xlsx`** (`16.5 KB (16,871 bytes)`) — Excel practice dataset
- 📄 **`Employees Datebase/Legal.xlsx`** (`15.9 KB (16,314 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Worksheet Names.pbix](Worksheet%20Names.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Employees Database'`, `'HR Database'`, `'HR Database2'`.

| Query | Saved source and applied steps |
|---|---|
| `'Employees Database'` | Source: `Folder.Files` (list files in a folder). `Filtered hidden files` (`Table.SelectRows`: filter rows) -> `Added custom` (apply this saved query step) |
| `'HR Database'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `'HR Database2'` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |

**Saved model relationships:** `'HR Database'.'Emp Code'` -> `'Employees Database'.'Emp Code'`; `'HR Database2'.'Emp Code'` -> `'Employees Database'.'Emp Code'`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep77-The-Logic-of-Thinking](../../07-Power-Query-Engine-and-M-Language/Ep77-The-Logic-of-Thinking/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep79-Transform-All-Columns ➡️](../../07-Power-Query-Engine-and-M-Language/Ep79-Transform-All-Columns/README.md)
