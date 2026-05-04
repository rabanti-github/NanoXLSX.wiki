# Getting Started with NanoXLSX

NanoXLSX is a small .NET library to create and read Microsoft Excel files (XLSX) without any dependency on Excel, Office, or COM interop.

---

## Installation

Install via NuGet:

```bash
dotnet add package NanoXLSX
```

Or search for **NanoXLSX** in the NuGet Package Manager inside Visual Studio.

---

## Creating a Workbook

A workbook is the top-level container. Pass the filename and the name of the first worksheet to the constructor:

```csharp
Workbook workbook = new Workbook("MyFile.xlsx", "Sheet1");
```

To create a workbook without an associated filename (e.g. for stream output):

```csharp
Workbook workbook = new Workbook(true); // true = use stream mode
```

---

## Managing Worksheets

Additional worksheets can be added at any time. The newly added sheet automatically becomes the active (current) worksheet:

```csharp
workbook.AddWorksheet("Sheet2");
```

Switch the active worksheet by name or index:

```csharp
workbook.SetCurrentWorksheet("Sheet1");
```

---

## Adding Cells

### Sequential insertion with `AddNextCell`

`AddNextCell` inserts a value at the current cursor position and advances the cursor. The default direction is column-by-column (left to right within a row):

```csharp
workbook.CurrentWorksheet.AddNextCell("Text");          // A1 → string
workbook.CurrentWorksheet.AddNextCell(123);             // B1 → integer
workbook.CurrentWorksheet.AddNextCell(true);            // C1 → bool
workbook.CurrentWorksheet.AddNextCell(DateTime.Now);    // D1 → DateTime
workbook.CurrentWorksheet.AddNextCell(new TimeSpan(1, 30, 0)); // E1 → TimeSpan
```

Move to the next row and continue:

```csharp
workbook.CurrentWorksheet.GoToNextRow();
workbook.CurrentWorksheet.AddNextCell(123.456d);        // A2 → double
```

### Inserting at a specific address

```csharp
workbook.CurrentWorksheet.AddCell("Hello", "B3");       // string address
workbook.CurrentWorksheet.AddCell("World", 2, 4);       // column 2, row 4 (zero-based → C5)
```

### Inserting a range

```csharp
var headers = new List<object> { "Name", "Age", "City" };
workbook.CurrentWorksheet.AddCellRange(headers, new Address(0, 0), new Address(2, 0)); // A1:C1
```

### Formulas

```csharp
workbook.CurrentWorksheet.AddNextCellFormula("B1*22");
workbook.CurrentWorksheet.AddNextCellFormula("ROUNDDOWN(A2,1)");
workbook.CurrentWorksheet.AddNextCellFormula("PI()");
```

---

## Cell Direction

The cursor direction can be changed per worksheet:

```csharp
// Default: column-by-column (ColumnToColumn)
workbook.CurrentWorksheet.CurrentCellDirection = Worksheet.CellDirection.ColumnToColumn;

// Row-by-row (top to bottom within a column)
workbook.CurrentWorksheet.CurrentCellDirection = Worksheet.CellDirection.RowToRow;

// Disable automatic movement — every AddCell call requires an explicit address
workbook.CurrentWorksheet.CurrentCellDirection = Worksheet.CellDirection.Disabled;
```

---

## Shorthand Notation (`WS`)

The `WS` shorthand object on a workbook provides a fluent, compact API for adding values and navigating the sheet:

```csharp
Workbook wb = new Workbook("Shortener.xlsx", "Sheet1");

wb.WS.Value("Some Text");                        // A1
wb.WS.Value(58.55, BasicStyles.DoubleUnderline); // B1 — value with style
wb.WS.Right(2);                                  // skip 2 columns → E1
wb.WS.Value(true);                               // E1

wb.AddWorksheet("Sheet2");
wb.CurrentWorksheet.CurrentCellDirection = Worksheet.CellDirection.RowToRow;
wb.WS.Value("Line 1");                           // A1
wb.WS.Formula("=A1");                            // A2
wb.WS.Down();                                    // skip one row → A4
wb.WS.Value("Line 4", BasicStyles.Bold);         // A4

wb.Save();
```

Navigation helpers: `WS.Right(n)`, `WS.Down(n)`, `WS.Left(n)`, `WS.Up(n)` — all accept an optional step count.

---

## Styling

### Using predefined `BasicStyles`

```csharp
workbook.CurrentWorksheet.Cells["A1"].SetStyle(BasicStyles.Bold);
workbook.CurrentWorksheet.Cells["B1"].SetStyle(BasicStyles.Italic);
workbook.CurrentWorksheet.Cells["C1"].SetStyle(BasicStyles.BorderFrame);
workbook.CurrentWorksheet.Cells["D1"].SetStyle(BasicStyles.DoubleUnderline);
```

Apply a style directly when inserting:

```csharp
workbook.CurrentWorksheet.AddNextCell("Highlighted", BasicStyles.Bold);
```

### Building a custom style

```csharp
Style s = new Style();
s.CurrentFill.SetColor("FF22FF11", Fill.FillType.FillColor);      // green fill
s.CurrentFont.Underline = Font.UnderlineValue.Double;
s.CurrentCellXf.HorizontalAlign = CellXf.HorizontalAlignValue.Center;

workbook.CurrentWorksheet.Cells["B2"].SetStyle(s);
```

Styles can be copied and partially modified:

```csharp
Style s2 = s.CopyStyle();
s2.CurrentFont.Italic = true;
workbook.CurrentWorksheet.AddNextCell(false, s2);
```

Start from a predefined style and adjust:

```csharp
Style s3 = BasicStyles.Strike;
s3.CurrentCellXf.TextRotation = 45;
s3.CurrentCellXf.VerticalAlign = CellXf.VerticalAlignValue.Center;
workbook.CurrentWorksheet.Cells["B4"].SetStyle(s3);
```

---

## Saving a Workbook

### Save to the workbook's own filename

```csharp
workbook.Save();
```

### Save to a different file path

```csharp
workbook.SaveAs("output/Report.xlsx");
```

### Save to a stream

Pass `true` as the second argument to keep the stream open after writing:

```csharp
using (MemoryStream ms = new MemoryStream())
{
    workbook.SaveAsStream(ms, true);  // keep stream open
    ms.Position = 0;
    // use ms …
}

using (FileStream fs = new FileStream("output.xlsx", FileMode.Create))
{
    workbook.SaveAsStream(fs);        // stream is closed after writing
}
```

### Save asynchronously

```csharp
Workbook workbook = new Workbook("Report.xlsx", "Sheet1");
workbook.WS.Value("Hello");
workbook.WS.Value(42);
await workbook.SaveAsync();
```

---

## Reading a Workbook

### Load from a file

```csharp
using NanoXLSX.Extensions;

Workbook wb = WorkbookReader.Load("MyFile.xlsx");
Console.WriteLine(wb.CurrentWorksheet.SheetName);

foreach (KeyValuePair<string, Cell> entry in wb.CurrentWorksheet.Cells)
{
    Cell cell = entry.Value;
    Console.WriteLine($"{cell.CellAddress}: {cell.Value} ({cell.DataType})");
}
```

Useful address helpers after loading:

```csharp
Address? last     = wb.CurrentWorksheet.GetLastCellAddress();
Address? lastData = wb.CurrentWorksheet.GetLastDataCellAddress();
```

### Load from a stream

```csharp
using (FileStream fs = new FileStream("MyFile.xlsx", FileMode.Open))
{
    Workbook wb = WorkbookReader.Load(fs);
    // use wb …
}
```

### Load asynchronously

```csharp
// From file
Workbook wb = await WorkbookReader.LoadAsync("MyFile.xlsx");

// From stream
using (FileStream fs = new FileStream("MyFile.xlsx", FileMode.Open))
{
    Workbook wb2 = await WorkbookReader.LoadAsync(fs);
}
```

---

## Minimal End-to-End Example

```csharp
using NanoXLSX;
using NanoXLSX.Extensions;
using NanoXLSX.Styles;

// Write
Workbook wb = new Workbook("Demo.xlsx", "Data");
wb.CurrentWorksheet.AddNextCell("Name");
wb.CurrentWorksheet.AddNextCell("Score");
wb.CurrentWorksheet.GoToNextRow();
wb.CurrentWorksheet.AddNextCell("Alice");
wb.CurrentWorksheet.AddNextCell(95);
wb.Save();

// Read back
Workbook loaded = WorkbookReader.Load("Demo.xlsx");
foreach (var pair in loaded.CurrentWorksheet.Cells)
    Console.WriteLine($"{pair.Key}: {pair.Value.Value}");
```
