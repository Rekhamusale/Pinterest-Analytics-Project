# Topic 29: Understanding VBA Code

## Overview
This project covers the fundamentals of understanding and writing VBA (Visual Basic for Applications) code in Microsoft Excel.

The objective was to understand how VBA interacts with Excel worksheets, cells, ranges, formulas, formatting, variables, conditions, loops, and functions.

## Tools Used
- Microsoft Excel 2024
- Visual Basic for Applications (VBA)
- Excel Macro-Enabled Workbook (.xlsm)

## Practice Workbook
`Understanding_VBA_Code_Practice.xlsm`

## Dataset
Created a Sales_Data worksheet containing eight products with the following columns:

- Product
- Category
- Region
- Units Sold
- Unit Price

## Topics Practised

### 1. VBA Fundamentals
- Understanding Sub and End Sub.
- Creating and running VBA procedures.
- Understanding Objects, Properties and Methods.
- Using Range() and Cells() references.

### 2. Working with Excel Cells
- Using the Value property to insert text and numbers.
- Using the Formula property to insert Excel formulas.
- Selecting and activating cells.
- Clearing cell contents using ClearContents.

### 3. Formatting with VBA
- Font.Bold
- Font.Color
- Interior.Color
- RGB() function
- With...End With statement.

### 4. Variables and Data Types
Practised declaring variables using Dim.

Explored:
- Integer
- Long
- Double
- String
- Boolean
- Date

### 5. Conditional Statements and Loops
- If...Then...Else
- For...Next
- Combining conditions with loops.
- Checking sales performance for multiple products.
- Writing Good Sales or Low Sales into column G.

### 6. VBA Functions
Created a custom function:

`CalculateTotal(units, price)`

Used this function in Excel:

`=CalculateTotal(D2,E2)`

Applied the function to calculate total sales for all eight products.

### 7. Additional VBA Concepts
- Comments using apostrophes.
- Option Explicit.
- MsgBox.
- Error handling using On Error GoTo.
- Calling one Sub procedure from another.
- Understanding VBA compilation.

## Practical Results
- Inserted text and numeric values using VBA.
- Calculated product sales using cell references.
- Applied formatting through VBA.
- Classified products based on units sold.
- Calculated total sales for eight products.
- Created and tested a reusable custom Excel function.
- Practised error handling and procedure calls.

## Key Learning
This project helped develop an understanding of how VBA code works and how Excel tasks can be automated through programming.

It also introduced the use of variables, conditions, loops, functions, and error handling for building more efficient Excel automation solutions.

## Status
Completed – Topic 29: Understanding VBA Code.