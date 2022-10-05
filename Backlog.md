# V2.x
## Mandatory
- Bug fixes
- Backports to PicoXLSX and NanoXLSX4j
- Definition of plugin structure (preparation of  modularization)

## Optional
- Migration from Sandcastle to Doxygen or similar, to enable GitHub Actions for documentation generation
- Automatization of release process by GitHub Actions
  * Compilation and deployment of release
  * Deployment of NuGet package

# V3.x
## Mandatory
### Core
- Replacement of number and string values in style components to enums according to specs
- Cell inline formatting
- Conditional formatting
- Data validation (on cells)
### Formulas
- Introduction of a formula extension (package) adapted to the AddFormula function

## Optional / Requests
- Cell.Range(startColumn, startRow, endColumn, endRow))
- Workbooks.Add("name") which return a new workbook
- Worksheets.Exists(string WorksheetName)
- Convenience function for freezing the first row/column/both
- Flag to disable or enable setting the current cell address when using AddCell()