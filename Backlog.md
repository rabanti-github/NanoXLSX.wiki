# V2.x
## Mandatory -> V2 has reached end of life
- <strike>Bug fixes</strike>
- <strike>Backports to PicoXLSX and NanoXLSX4j</strike>
- <strike>Definition of plugin structure (preparation of  modularization)</strike>

## Optional
- <strike>Migration from Sandcastle to Doxygen or similar, to enable GitHub Actions for documentation generation</strike> --> Migrated to Doxygen (simplified API doc generation / deployment)

# V3.x
## Mandatory
### Core / Shared
- Data validation (on cells)
- <strike>Introduction of defined names for workbooks (https://github.com/rabanti-github/NanoXLSX/issues/79)</strike>

### Modules
#### Formulas
- Remove BasicFormulas from monolith*, and... 
- Introduction of a formula extension (essentials package) adapted to the AddFormula function with all known Excel formulas &rarr; Should solve: https://github.com/rabanti-github/NanoXLSX/issues/27

#### Formatting & Data
- <strike>Cell inline formatting</strike>
- Data validation
- Conditional formatting
- Introduction of a format builder extension, that covers all possible formatting values (e.g. Asian date/time formats or currencies)

#### Styles
<strike>- Replacement of number and string values in style components to enums according to specs</strke>
- Relocate basic styles from monolith* to styling module (essentials package)
<strike>- Introduce Theming (reference to color theme f.e.) &rarr; should probably use an injection function to add XML documents by a module (injection from plug-in module to XlsxWriter in Core package)</strike>

#### Security
- Introduction of contemporary worksheet protection algorithms
- Introduction of contemporary workbook protection / encryption
- Deycryption of encrypted workbooks during loading process

#### Misc
- Support for Workbook streaming (large files) &rarr; https://github.com/rabanti-github/NanoXLSX/issues/38 (<strike>[PoC by mla-alm](https://github.com/mla-alm/NanoXLSX/tree/mla-alm/stream)</strike> -> PoC is gone)  

## Optional / Requests

- Automatization of release process by GitHub Actions
  * Compilation and deployment of release
  * Deployment of NuGet package
- <strike>Cell.Range(startColumn, startRow, endColumn, endRow))</strike>
- Workbooks.Add("name") which return a new workbook
- Worksheets.Exists(string WorksheetName)
- Convenience function for freezing the first row/column/both
- Flag to disable or enable setting the current cell address when using AddCell() --> Currently AddCell() triggers the "cursor" to the next cell in the active cell direction
- Cell comments
- Cell auto-fit function (for column width and row height)
- Worksheet Tab color
- RichText parser for cell text input
- Writer / Reader performance improvements --> Partially realized with v3.1.0
- Cancellation for async operations to prevent OOM (https://github.com/rabanti-github/NanoXLSX/issues/80)
  - Load
  - Save
  - Copy Worksheet
  - Other

# Legend
`* The outdated v2.x library is meant as 'Monolith'`