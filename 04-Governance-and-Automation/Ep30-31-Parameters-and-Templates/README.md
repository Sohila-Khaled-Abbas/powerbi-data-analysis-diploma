# Episodes 30 - 31: Parameters

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `04-Governance-and-Automation`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 30** | Parameters | `14m 52s` | [Watch on YouTube](https://www.youtube.com/watch?v=OyhTs6jhBcM) | [Download Sample Data](https://drive.google.com/drive/folders/1v0-vZc1s-knXknWIxtitUEUBnNPL2jXO?usp=sharing) |
| **Ep. 31** | Templates & Parameters | `21m 18s` | [Watch on YouTube](https://www.youtube.com/watch?v=xmFHUOsRBmI) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1XiQ0E58f1yB_Ib6l8uJrZKp29m5gNRx8/edit?usp=sharing&ouid=106512834842891247892&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

### Part 30: Parameters | Ep. 30 | Microsoft Power BI Data Analysis Diploma

Creating and managing Power Query Parameters. Demonstrates dynamic filtering, parameterizing file paths, server names, database names, and threshold values.

**Key Skills & Concepts Covered:**
- ✅ **Creating Parameters in Power Query**
- ✅ **Dynamic File Path Configuration**
- ✅ **List & Query-based Parameter Suggestions**
- ✅ **Enabling Self-Service Parameter Updates**

### Part 31: Templates & Parameters | Ep. 31 | Microsoft Power BI Data Analysis Diploma

Building Power BI Templates (.pbit) combined with dynamic parameters. Shows how to distribute lightweight report definitions without data, prompting users for parameters upon launch.

**Key Skills & Concepts Covered:**
- ✅ **Exporting .pbit Template Files**
- ✅ **Template Deployment Workflows**
- ✅ **Runtime Parameter Prompting**
- ✅ **Securing Proprietary Data in Templates**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

#### Episode 30 Code Reference:

```powerquery
Source = Excel.Workbook(File.Contents(FilePathParameter), null, true)
```

#### Episode 31 Code Reference:

```powerquery
// .pbit saves report schema, visuals, and queries without data
// When opened, prompts for parameters (e.g., Year, ClientID, Path)
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📄 **`Essam Elsayad 13May26.xlsx`** (`16.7 MB (17,524,657 bytes)`) — Excel practice dataset
- 📊 **`New Template.pbit`** (`24.2 KB (24,776 bytes)`) — Power BI template model
- 📄 **`Change DataSource/EssamElsayad Full.xlsx`** (`67.4 MB (70,709,546 bytes)`) — Excel practice dataset
- 📄 **`Change DataSource/EssamElsayad Sample.xlsx`** (`16.7 MB (17,524,579 bytes)`) — Excel practice dataset
- 📊 **`Change DataSource/change data source.pbix`** (`21.7 MB (22,714,045 bytes)`) — Power BI Desktop solution model

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthroughs

These walkthroughs reflect the saved Power Query and semantic-model definitions in the linked Power BI files. They document the current file contents and do not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `dimCustomer`, `dimDate`, `dimEmployee`, `dimProduct`, `fctSales`.

| Query | Saved source and applied steps |
|---|---|
| `dimCustomer` | Source: `Excel.Workbook` (read an Excel workbook). `dimCustomer_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimDate` | Source: `Excel.Workbook` (read an Excel workbook). `dimDate_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimEmployee` | Source: `Excel.Workbook` (read an Excel workbook). `dimEmployee_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `dimProduct` | Source: `Excel.Workbook` (read an Excel workbook). `dimProduct_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |
| `fctSales` | Source: `Excel.Workbook` (read an Excel workbook). `fctSales_Sheet` (select the workbook object or navigation result) -> `Promoted Headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed Type` (`Table.TransformColumnTypes`: set column data types) |

**Saved model relationships:** `fctSales.CustomerID` -> `dimCustomer.CustomerID`; `fctSales.StockItemID` -> `dimProduct.StockItemID`.

### `New Template.pbit`

File: [New Template.pbit](New%20Template.pbit).

**Loaded model tables:** `dimCustomer`, `dimDate`, `dimProduct`, `fctSales`.

**Template parameters:** `File Path:` (required text parameter, no default saved); `Select Category` (required choice parameter, default `Corporate`; choices are `Novelty Shop`, `Computer Store`, `Supermarket`, `Gift Store`, and `Corporate`).

The `dimCustomer`, `dimDate`, and `dimProduct` queries each read an Excel worksheet using `File Path:`, promote the first row to headers, and set column types. The `fctSales` query follows the same source/header/type steps, then left-outer merges with `dimCustomer` on `CustomerID` and expands `CustomerCategoryName`.

**Saved model relationships:** `fctSales.CustomerID` -> `dimCustomer.CustomerID`; `fctSales.OrderDate` -> `dimDate.Date`; `fctSales.StockItemID` -> `dimProduct.StockItemID`.

> To reproduce these steps, open the PBIX or PBIT in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep28-29-Data-Source-Connections-Storage-Modes](../../04-Governance-and-Automation/Ep28-29-Data-Source-Connections-Storage-Modes/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md) | [Next: Ep32-33-Different-Data-Types ➡️](../../05-Data-Transformation/Ep32-33-Different-Data-Types/README.md)
