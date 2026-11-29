# Episode 34: Local Interpretation

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `05-Data-Transformation`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 34** | Local Interpretation | `17m 36s` | [Watch on YouTube](https://www.youtube.com/watch?v=NR93ZmJplk0) | [Download Sample Data](https://drive.google.com/drive/folders/1kXySoG8OwEKlbwOU4dIOR0P5Crt2qPTH?usp=sharing) |

---

## 🎯 Lesson Overview & Objectives

Mastering Local Interpretation and Culture-sensitive data parsing. Explains resolving international format conflicts (US MM/DD/YYYY vs UK/EU DD/MM/YYYY, comma vs period decimal separators).

**Key Skills & Concepts Covered:**
- ✅ **Culture-Specific Type Casting**
- ✅ **Resolving Date Inversion (MM/DD vs DD/MM)**
- ✅ **Decimal & Thousand Separator Discrepancies**
- ✅ **Using 'Using Locale...' in Power Query**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
Table.TransformColumnTypes(Source, {{"Date", type date}}, "en-GB"),
Table.TransformColumnTypes(Source, {{"Price", type number}}, "de-DE")
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Local Interpretation Essam Elsdayad.pbix`** (`245.2 MB (257,083,764 bytes)`) — Power BI Desktop solution model
- 📄 **`WideWorldImporters_2021-23.xlsx`** (`22.3 MB (23,408,295 bytes)`) — Excel practice dataset
- 📋 **`csv_wideworldimporters.csv`** (`19.9 MB (20,836,447 bytes)`) — CSV data file
- 📄 **`datatypes.xlsx`** (`31.5 KB (32,267 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Local Interpretation Essam Elsdayad.pbix](Local%20Interpretation%20Essam%20Elsdayad.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `'Data Types Overview'`, `'Datatype Number'`, `dimCustomer`, `dimDate`, `dimEmployee`, `dimStockItem`, `dimSupplier`, `fctPurchase`, `fctSales`, `fctSalesCSV`, `fctSalesXLSX`.

| Query | Saved source and applied steps |
|---|---|
| `'Data Types Overview'` | Source: `Excel.Workbook` (read an Excel workbook). `Data Types_Sheet` (select the workbook object or navigation result) -> `Removed Top Rows` (`Table.Skip`: skip leading rows) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type1` (`Table.TransformColumnTypes`: set column data types) -> `Add Time/Time/Timezon Column` (`Table.AddColumn`: add a custom or derived column) -> `Add Binary Column` (`Table.AddColumn`: add a custom or derived column) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) -> `Reordered Columns` (`Table.ReorderColumns`: reorder columns) |
| `dimCustomer` | Source: `Excel.Workbook` (read an Excel workbook). `dimCustomer_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimDate` | Source: `Excel.Workbook` (read an Excel workbook). `dimDate_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimEmployee` | Source: `Excel.Workbook` (read an Excel workbook). `dimEmployee_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimStockItem` | Source: `Excel.Workbook` (read an Excel workbook). `dimStockItem_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimSupplier` | Source: `Excel.Workbook` (read an Excel workbook). `dimSupplier_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `fctPurchase` | Source: `Excel.Workbook` (read an Excel workbook). `fctPurchase_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `fctSales` | Source: `Excel.Workbook` (read an Excel workbook). `fctSale_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Duplicated Column` (`Table.DuplicateColumn`: duplicate a column) -> `Reordered Columns` (`Table.ReorderColumns`: reorder columns) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) -> `Added Custom` (`Table.AddColumn`: add a custom or derived column) -> `Custom1` (`Table.AddColumn`: add a custom or derived column) -> `Custom2` (`Table.AddColumn`: add a custom or derived column) -> `Custom3` (`Table.AddColumn`: add a custom or derived column) -> `Changed Type1` (`Table.TransformColumnTypes`: set column data types) |
| `fctSalesCSV` | Source: `Csv.Document` (read a delimited text file). `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) |
| `fctSalesXLSX` | Source: `Excel.Workbook` (read an Excel workbook). `fctSale_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |

**Saved measures:** `Sales` (table `fctSales`).

**Saved model relationships:** `fctSales.CustomerID` -> `dimCustomer.CustomerID`; `fctPurchase.StockItemID` -> `dimStockItem.'Stock Item ID'`; `fctSales.StockItemID` -> `dimStockItem.'Stock Item ID'`; `fctPurchase.SupplierID` -> `dimSupplier.SupplierID`; `fctPurchase.OrderDate` -> `dimDate.Date`; `fctSales.OrderDate` -> `dimDate.Date`; `fctSales.'OrderDate - Copy'` -> `dimDate.Date`; `fctSales.SalespersonPersonID` -> `dimEmployee.'Employee ID'`; `fctSalesXLSX.CustomerID` -> `dimCustomer.CustomerID`; `fctSalesXLSX.StockItemID` -> `dimStockItem.'Stock Item ID'`; `fctSalesXLSX.OrderLineID` -> `fctSales.OrderLineID`.

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep32-33-Different-Data-Types](../../05-Data-Transformation/Ep32-33-Different-Data-Types/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep35-Custom-Columns ➡️](../../05-Data-Transformation/Ep35-Custom-Columns/README.md)
