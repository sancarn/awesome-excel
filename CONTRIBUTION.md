# Contributing

## Is your tool an Excel tool?

**If your tool's only connection to Excel is that it reads a table of values from a workbook, please don't submit it.** This applies even if Excel files are the only input format you support. Accepting pasted columns or offering CSV or XLSX downloads doesn't qualify a tool either.

For example, an invoice reconciler that matches IDs and amounts is out of scope. An auditor that traces an incorrect invoice total back to an overwritten formula in the source workbook is in scope. The difference is what the tool does with the workbook.

**Excel-specific functionality must be central to the recommendation.** Correctly handling number formats, hidden rows or merged cells during import is good practice. It doesn't by itself bring an unrelated tool into scope.

Import itself can also be the problem a tool solves. Examples include a library that reads legacy Excel file formats, a utility that recovers data from damaged workbooks, or a connector that brings a new data source into Excel as a refreshable table.

**Excel can be the source or the destination.** A tool that works only with CSV files can qualify if it solves an Excel-specific problem along the way. For example, a Shopify CSV checker can qualify if it helps users catch barcodes that lost leading zeros or were saved in scientific notation after editing in Excel. Checking Shopify's required columns alone is out of scope.

In your issue or pull request, show the Excel problem, how the tool solves it and what makes that solution [worth recommending](CURATION.md#what-makes-something-awesome).

### Exception for Microsoft Office integrations

Maintainers may include exceptional tools that integrate Excel with another Microsoft Office application when no suitable companion Awesome list exists. If a more appropriate list becomes available, maintainers may move the entry there.

## Posts written by AI agents

Every issue, pull request or comment written by an AI agent in this repository must start with this banner. Replace `<model-name>` with the model's name and `<creator>` with the name or username of the person the agent represents.

```markdown
> [!NOTE]
> 🤖 **Written by <model-name> on behalf of <creator>**
```

**Example**

> [!NOTE]
> 🤖 **Written by GPT-6.3 Astra on behalf of sancarn**

## Excel formula learning resources

Submit interactive Excel formula courses and practice tools as a pull request to the [Excel Learning Comparison repository](https://github.com/sancarn/excel-learning-comparrison/pulls).

Please do not open a pull request to add these resources to awesome-excel. Maintainers will close those pull requests without reviewing the submission.
