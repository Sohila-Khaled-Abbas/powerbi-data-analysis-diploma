# Episode 81: Try & Otherwise

> **Course:** Microsoft Power BI Data Analysis Diploma (دبلومة تحليل البيانات)  
> **Instructor:** Essam Elsayed (عصام الصياد) - Microsoft Certified Trainer  
> **Module:** `07-Power-Query-Engine-and-M-Language`

---

## 📺 Video Information

| Episode | Title | Duration | YouTube Link | Official Sample Data |
|:-------:|:------|:--------:|:------------:|:--------------------:|
| **Ep. 81** | Try & Otherwise | `12m 17s` | [Watch on YouTube](https://www.youtube.com/watch?v=YTZEzXVY8IA) | [Download Sample Data](https://docs.google.com/spreadsheets/d/1MCI_gLq5mbBFYjSXrsDS-Vq0ih8FF8jP/edit?usp=sharing&ouid=106512834842891247892&rtpof=true&sd=true) |

---

## 🎯 Lesson Overview & Objectives

Defensive Programming with Try & Otherwise in Power Query. Teaches catching run-time evaluation exceptions gracefully, substituting fallbacks, and extracting structured error records.

**Key Skills & Concepts Covered:**
- ✅ **Try ... Otherwise Syntax**
- ✅ **Catching Exceptions Gracefully**
- ✅ **Inspecting Error Records (Reason, Message, Detail)**
- ✅ **Zero-Downtime Production ETL**

---

## 💡 Key Technical Notes & Formulas / M Language Snippets

```powerquery
try Number.FromText([TextVal]) otherwise 0

// Inspecting detailed error metadata:
Result = try [Calculation],
Status = if Result[HasError] then Result[Error][Message] else Result[Value]
```

---

## 📁 Practice Files in this Repository

This episode folder contains the following hands-on practice assets:

- 📊 **`Try and Otherwise.pbix`** (`26.1 KB (26,692 bytes)`) — Power BI Desktop solution model
- 📄 **`Try and Otherwise.xlsx`** (`14.9 KB (15,219 bytes)`) — Excel practice dataset

> 💡 **How to use:** Open `.pbix` files in **Microsoft Power BI Desktop**; and Open `.xlsx` files in **Microsoft Excel** to inspect source tables, verify data types, and follow along with the transformations.
---

## Power BI File Walkthrough

This walkthrough reflects the saved Power Query and semantic-model definitions in [Try and Otherwise.pbix](Try%20and%20Otherwise.pbix). It documents the current file contents and does not infer steps from the lecture. Machine-specific source paths are intentionally omitted.

**Loaded model tables:** `Case-1`, `Case-2`.

| Query | Saved source and applied steps |
|---|---|
| `Case-1` | Source: `Excel.Workbook` (read an Excel workbook). `Navigation 1` (select the workbook object or navigation result) -> `Promoted headers` (`Table.PromoteHeaders`: promote the first data row to headers) -> `Changed column type` (`Table.TransformColumnTypes`: set column data types) -> `Added custom` (`Table.TransformColumnTypes`: set column data types) |

> To reproduce these steps, open the PBIX in Power BI Desktop and inspect the named query in **Transform data -> Applied Steps**. Verify local source parameters and paths before refreshing.

## 📝 Self-Study & Hands-On Practice Checklist

- [ ] Watch the lecture video carefully and take notes.
- [ ] Replicate the Power Query transformations step-by-step.
- [ ] Verify the column data types and ensure no errors in the Applied Steps window.
- [ ] Check Query Folding status (right-click final step -> *View Native Query* where applicable).
- [ ] Apply and close into the Data Model and verify table relationships.

---

## 🧭 Navigation

[⬅️ Previous: Ep80-Null-Coalescing-Operator](../../07-Power-Query-Engine-and-M-Language/Ep80-Null-Coalescing-Operator/README.md) | [📂 Module Overview](../README.md) | [🏠 Main Course Catalog](../../README.md)
