# Episode 35: Custom Columns

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `05-Data-Transformation`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 35** | Custom Columns | `29m 15s` | [Watch on YouTube](https://www.youtube.com/watch?v=wzDHUwIVT_I) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1b7VSsw7VT5YYqML7oA_hgG1IbR1RZT7Z/edit?usp=sharing&ouid=106512834842891247892&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Creating Custom Columns in Power Query using M Language expressions. Covers arithmetic calculations, string formatting, date differences, and conditional evaluation.

**Key Skills & Concepts Covered:**
- ✅ **Table.AddColumn Architecture**
- ✅ **Syntax of Custom Column Expressions**
- ✅ **Working with Record Context (each keyword)**
- ✅ **Optimizing Custom Column Calculations**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Table.AddColumn(Source, "Profit", each [Revenue] - [Cost], Currency.Type)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Custom CL.pbix`** (`6.2 MB (6,491,035 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Custom CL.pbix](Custom%20CL.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `dimCustomer`, `dimDate`, `dimEmployee`, `dimStockItem`, `dimSupplier`, `fctPurchase`, `fctSale`, `'Unique Languages'`.

| Query | Saved source and applied steps |
|---|---|
| `dimCustomer` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `dimDate` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `dimEmployee` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `dimStockItem` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `dimSupplier` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `fctPurchase` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) |
| `'Unique Languages'` | Source: a preceding query or inline M expression. No additional top-level Applied Steps are saved. |

**Saved model relationships:** `fctSale.CustomerID` -> `dimCustomer.CustomerID`; `fctPurchase.StockItemID` -> `dimStockItem.'Stock Item ID'`; `fctSale.StockItemID` -> `dimStockItem.'Stock Item ID'`; `fctPurchase.SupplierID` -> `dimSupplier.SupplierID`; `dimEmployee.Languages` -> `'Unique Languages'.Languages`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep34-Local-Interpretation](../../05-Data-Transformation/Ep34-Local-Interpretation/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep36-Conditional-Columns ➡️](../../05-Data-Transformation/Ep36-Conditional-Columns/README.md)
