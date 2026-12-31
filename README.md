# awesome-excel

A curated list of awesome Microsoft Excel resources - This is heavily WIP, so please feel free to contribute / upload ideas to issues!

See the [curation guidelines](CURATION.md) for the list's scope and what makes a resource worth including.

## Symbology

Because of the nature of Excel, sometimes businesses have made commercial addins, meaning not all of these resources are free. Additionally, some resources might be password protected. As such we utilise the following symbols to denote the status of the resource.

[o_paid]: ./resources/Money.svg
[o_pass]: ./resources/Padlock.svg "Spreadsheet is passwordprotected"

- [![o_pass]](#-) - Workbook is password protected.
- [![o_paid]](#- "Link includes/leads to paid content") - Link includes/leads to paid content

## Contents

- [See Also](#see-also)
- [Formulas and Data Pipelines](#formulas-and-data-pipelines)
  - [Power Query](#power-query)
- [Addins](#addins)
- [Templates](#templates)
- [Examples](#examples)
  - [Fractals](#fractals)
- [External Tools](#external-tools)
- [Development](#development)
  - [Libraries](#libraries)
- [Learning Resources](#learning-resources)
  - [YouTube Channels](#youtube-channels)
  - [Books](#books)
  - [Courses](#courses)

## See Also

We have a number of other awesome lists for Microsoft Office related topics:

- ![GHStars](https://img.shields.io/github/stars/sancarn/awesome-vba?style&logo=github&label) [awesome-vba](https://github.com/sancarn/awesome-vba) - A curated list of awesome VBA resources

## Formulas and Data Pipelines

- ![GHStars](https://img.shields.io/github/gist/stars/f8553c149684e39bb499249e39f01017?style&logo=github&label) [Unpivot Toolkit](https://gist.github.com/Medohh2120/f8553c149684e39bb499249e39f01017) - Reusable Excel LAMBDAs for unpivoting multi-level headers with fill-down/fill-right handling, plus targeted column splitting. Requires Microsoft 365.
- ![GHStars](https://img.shields.io/github/stars/xxAFLabsxx/spreadsheet-compat?style&logo=github&label) [Can I Spreadsheet?](https://canispreadsheet.com/) - Cross-app formula compatibility reference — does a function/formula work the same in Excel, Google Sheets and LibreOffice? LibreOffice results are produced by actually executing each formula (across several versions), not scraped from docs. Also has a paste-a-formula checker with an Excel↔Sheets migration report and an open CC BY dataset.
- ![GHStars](https://img.shields.io/github/gist/stars/13e1c25374ef9de7d708e43db9e0f442?style&logo=github&label) [Vertex42 LAMBDA Library](https://www.vertex42.com/lambda/) - A free, documented collection of custom worksheet functions built with `LAMBDA`, without VBA. Includes interpolation, cubic splines, numerical integration and matrix functions, with example workbooks.
- ![GHStars](https://img.shields.io/github/stars/taruma/feidlambda?style&logo=github&label) [feidlambda (including feidmath)](https://github.com/taruma/feidlambda) - MIT-licensed Excel LAMBDA functions for dynamic-array workflows, interpolation, active/passive 3D rotations and point-in-polygon tests. Includes visual example workbooks; documentation primarily Indonesian. Requires modern Excel.

### Power Query

- ![GHStars](https://img.shields.io/github/stars/Hugoberry/powerquery-driverless?style&logo=github&label) [powerquery-driverless](https://github.com/Hugoberry/powerquery-driverless) - Free, Apache-2.0 Power Query M readers for SQLite, Access, DBF, SPSS, Stata and other binary formats without installed drivers. Best suited to modest file snapshots; format and host limitations apply.

## Addins

- [![o_paid]](#- "Free Standard tier; broader command authoring requires a paid licence") [OA Robot](https://www.oarobot.com/) - Searchable command palette for reusable Excel formulas, LAMBDAs, VBA macros and Power Query routines, with shareable command collections. Free Standard tier; broader command authoring requires a paid licence. Requires Microsoft 365 Excel on Windows 10/11 with an Intel/AMD processor.

### VSTO Addins

- [![o_paid]](#- "Trial exists, License paid for") [Arixcel](https://www.arixcel.com/) - Arixcel a great addin for auditing, exploring and understanding formulas in other Excel spreadsheets.
- [![o_paid]](#- "Trial exists, License paid for") [Macabacus](https://macabacus.com/) - Keyboard shortcuts for Excel on steroids. This also has formula auditing tools. You can find out more on their [youtube channel](https://www.youtube.com/@Macabacus-Inc)

### COM Addins

- [![o_paid]](#- "Paid licenses exist for support") [QueryStorm](https://querystorm.com/features/sql-querying/) - QueryStorm is a free for personal use COM addin that allows you to query data from Excel and other spreadsheets. Paid plans are available for larger teams.

### OfficeJS Addins

- ![GHStars](https://img.shields.io/github/stars/psteckler/daubee?style&logo=github&label) [Daubee](https://github.com/psteckler/daubee) - Checks unit and currency consistency in worksheet formulas, with cell/range annotations, unit inference and mismatch explanations. Installed by sideloading.
- [![o_paid]](#- "Free trial exists, else payment required") [Chart Expo](https://appsource.microsoft.com/en-us/product/office/wa104380662?tab=overview) - Create beautiful charts in Excel with Chart Expo. Likely uses d3.js under the hood.
- ![GHStars](https://img.shields.io/github/stars/e2d3/e2d3?style&logo=github&label) [E2D3](https://appsource.microsoft.com/en-us/product/office/WA104379169?tab=Overview) - E2D3 uses d3.js to build some nice graph templates.
- ![GHStars](https://img.shields.io/github/stars/microsoft/Excel-Labs?style&logo=github&label) [Excel-labs](https://aka.ms/get-afe) - Advanced Formula Environment for making software with `Lambda` formulae.
- [Vertex42 Template Gallery](https://www.vertex42.com/apps/templategallery.html) - A gallery of 400 free spreadsheet and document templates. You can also browse the templates [here](http://apps.vertex42.com/templategallery).

### VBA Addins

- [ASF addin](https://github.com/ECP-Solutions/ASF/blob/main/excel/README.md) - Use the [ASF](https://github.com/ECP-Solutions/ASF) programming language in your workbook formulas or execute reusable scripts from a script library.
- [![o_paid]](#- "Payment required") [Peltier Tech Charts](https://peltiertech.com/charts-for-excel/) - Need a chart that’s not native to Excel? Peltier Tech makes Cycle Plots, Step Charts, Clustered AND Stacked Column or Bar Charts, and more.
- [Developer specific Addins](https://github.com/sancarn/awesome-vba?tab=readme-ov-file#addins) - See Awesome-VBA for addins that are specific to VBA developers.
- [Gil’s Excel Auditor](https://excelauditor.innerfield.com/) - Free precedent and dependent tracer along with a keyboard macro suite to enable fast building and auditing of financial models.

### macOS Tools

- [![o_paid]](#- "Free trial exists, else payment required") [Mac Excel Shortcuts](https://maccove.com) - Replicates familiar Excel keyboard shortcuts for Windows migrators on macOS.

## Templates

- ![GHStars](https://img.shields.io/github/stars/TMailletFR/ProjectEngine?style&logo=github&label) [ProjectEngine](https://github.com/TMailletFR/ProjectEngine) - Open-source scheduling engine for Excel. Dependencies, calendars, and constraints calculate the critical path, float, Gantt, dashboard, and S-curve.
- ![GHStars](https://img.shields.io/github/stars/jarbaslabs/calibration-tracker?style&logo=github&label) [Gage R&R Excel template](https://jarbaslabs.dev/calibration/gage-rr-excel-template/) - Average & Range gage R&R study (AIAG MSA, up to 10 parts x 3 operators x 3 trials) built from live worksheet formulas: type readings into the yellow cells and EV, AV, GRR, PV, %GRR, %Tolerance and ndc recalculate, with conditional formatting on ranges above the control limit. No macros. [Direct .xlsx download](https://jarbaslabs.dev/calibration/gage-rr-excel-template/gage-rr-excel-template.xlsx); MIT [source](https://github.com/jarbaslabs/calibration-tracker).

## Examples

- ![GHStars](https://img.shields.io/github/stars/AdamAIliu/ai-business-decisions?style&logo=github&label) [Pricing an AI audio guide](https://github.com/AdamAIliu/ai-business-decisions/blob/main/en/lessons/22.md) - Should a museum pay per recording attempt or per approved track? Vary the number of free retakes in the [Excel workbook](https://github.com/AdamAIliu/ai-business-decisions/blob/main/tools/01-ai-pricing.xlsx) to see how each quote affects the museum’s budget and the studio’s margin. English and Chinese worksheets.
- [Enigma-123](https://wjhladik.github.io/enigma-123.html) - An Enigma machine simulation built with worksheet formulas, using LET and dynamic arrays to model rotors and a plugboard.
- [Project Euler 1-100 in Excel](https://www.reddit.com/r/excel/comments/1qyn9oy/i_solved_project_euler_problems_1100_entirely_in/) - Solutions to the first 100 Project Euler problems using only worksheet formulas and named LAMBDAs, including custom large-number arithmetic. Downloadable workbook; requires modern Excel.
- ![GHStars](https://img.shields.io/github/stars/CarlKCarlK/excel-3d-robot-arm?style&logo=github&label) [Excel 2D & 3D Robot Arm](https://github.com/CarlKCarlK/excel-3d-robot-arm) - A playable workbook that models 2D and 3D robot arms with spreadsheet formulas, charts, form controls, and Solver.
- [Interactive 3D Rubik's Cube](https://www.reddit.com/r/excel/comments/1ingef6/i_made_an_interactive_3d_rubiks_cube_simulator_in/) - Formula-only cube simulator. Checkboxes drive the moves through iterative calculation, with no VBA.
- [15 Puzzle](https://www.reddit.com/r/excel/comments/1k79oqu/i_made_15_puzzle_in_excel_using_formulas_only_no/) - Formula-only sliding puzzle. Iterative calculation and `LAMBDA` generate solvable scrambles and swap adjacent tiles, with no VBA.
- [QR code generator](https://drive.google.com/file/d/1QGAP3RawTAqlDLSME_erQcXprZOM3p87/view) - Formula-only QR workbook. No macros, add-ins, special fonts, or internet access. [Showcase](https://www.reddit.com/r/excel/comments/1tgsicn/showcase_qr_code_generator_in_excel_without/).
- ![GHStars](https://img.shields.io/github/stars/ianand/spreadsheets-are-all-you-need?style&logo=github&label) [Spreadsheets Are All You Need](https://github.com/ianand/spreadsheets-are-all-you-need/releases/tag/v0.6.1) - Ishan Anand's implementation of GPT-2 in an Excel workbook, using worksheet formulas to make the model's weights, attention calculations and intermediate results inspectable cell by cell.

### Fractals

- [Mandelbrot Set in Excel](https://www.reddit.com/r/excel/comments/xqfmms/drawing_the_mandelbrot_set_in_excel/) - A fractal visualisation built using iterative calculation and colour-scale conditional formatting. Includes a downloadable workbook and a video explaining the spreadsheet techniques.
- [Koch Snowflake in Excel](https://www.reddit.com/r/excel/comments/1presh0/plotting_the_koch_snowflake_in_excel/) - Formula-generated Koch and anti-Koch fractal curves combined into an intricate snowflake using dynamic arrays and scatter charts. Includes the formulas and an optimized revision.
- [Barnsley Fern in Excel](https://www.reddit.com/r/excel/comments/1n4zbxe/) - Generates a fractal fern with one worksheet formula, using complex numbers to carry coordinates through `SCAN`. Includes the full formula and scatter-chart instructions; requires Microsoft 365.

## External Tools

- [OrgChartKit](https://orgchartkit.com/) - Free browser tool that turns Excel or CSV employee lists into editable PowerPoint org charts, with row-level reporting checks. No registration; up to 100 people per list.
- [ExcelTool.io](https://www.exceltool.io/) - Free online tools to convert, view, edit, and repair Excel files. Most tools run in the browser.
- [![o_paid]](#- "Free tier available; Pro is a one-time purchase") [Table to Excel (Export Button)](https://chromewebstore.google.com/detail/heiihlboddffjcbfmcfokgilkoecloph) - Browser extension for Chrome and Edge that exports supported web tables to XLSX or CSV, with automatic number and date conversion. Table processing runs locally in the browser.
- [pdf2xlsx-checksum](https://github.com/GeunwooH/pdf2xlsx-checksum) - Open-source (MIT) Python command-line tool that converts ruled tables in PDFs to XLSX, one sheet per table, and adds a checksum sheet comparing each table's count and sum of numbers with the numbers read directly from the PDF text, so dropped or altered values are flagged. Scanned pages use OCR and are always flagged for manual review.
- ![GHStars](https://img.shields.io/github/stars/ww1049282751/shopify-csv-preflight?style&logo=github&label) [shopify-csv-preflight](https://github.com/ww1049282751/shopify-csv-preflight) - Checks Shopify and WooCommerce CSV files after editing in Excel. Flags barcodes in scientific notation, UPCs that may have lost leading zeros, and prices with decimal commas. Free, MIT-licensed command-line tool for Node.js 18+.

## Art

- [George Lungu](https://www.youtube.com/watch?v=mlJYhXNky3g)'s amazing Excel 2003 animationsn and the maker of the [Excel roller coaster](https://youtu.be/IrVA1BBHFHw). Though these kinds of animations aren't really possible in the bloated 2008+ versions of Excel, George shows us some frankly incredible simulations and animations which were doable in Excel 2003. He hasn't posted any animations in about 5 years, but still [his website](https://excelunusual.com/) and [youtube channel](https://www.youtube.com/@EngineeringFun) show off some of the greatest Excel art of all time.
- [Tatsuo Horiuchi](https://youtu.be/OrwBc6PwAcY)'s art made entirely in Excel. This is very cool! More can be found [here](https://mymodernmet.com/tatsuo-horiuchi-excel-spreadsheet-paintings/).
- [Emma Stevens](https://design-milk.com/spreadsheet-architecture-of-emma-stevens/)' ASCII art landscapes in Excel.
- [Film made entirely in Excel](https://www.reddit.com/r/excel/comments/1xyxk2g/film_made_entirely_in_excel/) - A film showcasing Excel as an animation medium. [Watch on Vimeo](https://vimeo.com/1241981102).

## Learning Resources

### YouTube Channels

- [HotSheets](https://www.youtube.com/@HotSheets) - Excel formulae explained visually.
- [Excel Visual](https://www.youtube.com/@ExcelVisual) - Tutorials for building interactive Excel dashboards, combining custom chart designs, Pivot Tables, slicers and formulas for business reporting.
- [![o_paid]](#- "Links to paid content") [Other Levels](https://www.youtube.com/@OtherLevels/videos) - A creator of beautiful modern looking dashboards. They also have a [website](https://other-levels.com/) full of templates, courses and more.
- [WiseOwl - VBA Tutorials](https://www.youtube.com/watch?v=KHO5NIcZAc4&list=PLNIs-AWhQzckr8Dgmgb3akx_gFMnpxTN5) - Beginner tutorials for Excel VBA beginners.

### Books

### Courses

- [Excel Learning Comparison](https://sancarn.github.io/excel-learning-comparrison/) - Compare interactive courses for learning Excel formulas by cost, lesson content and how closely their practice sheets match desktop Excel.

### Misc

- [Beautify your charts](https://i.imgur.com/WntrM6p.gif) - A short gif showing how to make charts more impactful and beautiful.

## Development

- [CalcReceipt worked example](https://github.com/israeldi/flamingo-api-examples/tree/main/calcreceipt/demo) - See why an XLSX reader can return 999 for a formula that adds 10 and 2. Compare saved formula results before and after LibreOffice recalculation in two free workbooks and a cell-by-cell report. No API key required for the example.
- ![GHStars](https://img.shields.io/github/stars/Excel-DNA/ExcelDna?style&logo=github&label) [Excel-DNA](https://excel-dna.net/) - Excel-DNA is a free, open source, cross-platform, high-performance, native-based, C# Excel add-in framework.
- ![GHStars](https://img.shields.io/github/stars/xlwings/xlwings?style&logo=github&label) [![o_paid]](#- "Open source; xlwings PRO is paid") [xlwings](https://www.xlwings.org/) - Call Python from Excel and Excel from Python, on Windows, macOS, and Excel on the web. Supports scripting and macros, NumPy and pandas, and UDFs on Windows. The open-source library is free; xlwings PRO is a paid tier.
- ![GHStars](https://img.shields.io/github/stars/lucafrance/matita?style&logo=github&label) [matita](https://github.com/lucafrance/matita) - Python bindings for the live Office COM object model (Excel, Word, PowerPoint, Outlook), with a VBA-like API. Windows only; requires the Office apps.
- ![GHStars](https://img.shields.io/github/stars/RedSiege/EXCELntDonut?style&logo=github&label) [EXCELntDonut](https://github.com/RedSiege/EXCELntDonut) - Python generator that turns C# into an Excel 4.0 (XLM) macro which runs that code in memory. Last updated in 2020.

### Libraries

Libraries for working with workbook files outside Excel:

- ![GHStars](https://img.shields.io/github/stars/ExcelDataReader/ExcelDataReader?style&logo=github&label) [ExcelDataReader](https://github.com/ExcelDataReader/ExcelDataReader) - Lightweight C# library for reading Microsoft Excel files (Excel 2.0 through Microsoft 365).
- ![GHStars](https://img.shields.io/github/stars/exceljs/exceljs?style&logo=github&label) [ExcelJS](https://github.com/exceljs/exceljs) - JavaScript library for reading, manipulating, and writing spreadsheet data and styles to XLSX and JSON.
- ![GHStars](https://img.shields.io/github/stars/dfinke/ImportExcel?style&logo=github&label) [ImportExcel](https://github.com/dfinke/ImportExcel) - PowerShell module to import and export spreadsheets without Excel installed.
- ![GHStars](https://img.shields.io/github/stars/qax-os/excelize?style&logo=github&label) [Excelize](https://github.com/qax-os/excelize) - Go library for reading and writing XLAM, XLSM, XLSX, XLTM, and XLTX files.
- ![GHStars](https://img.shields.io/github/stars/kodatahq/xle?style&logo=github&label) [xle](https://github.com/kodatahq/xle) - Rust engine, command-line tool and MCP server for AI agents that edits XLSX and XLSM files in place: it rewrites only the changed cells and copies every other part of the file byte for byte, so charts, pivot tables, macros and formatting are kept. AGPL-3.0 or commercial licence.
