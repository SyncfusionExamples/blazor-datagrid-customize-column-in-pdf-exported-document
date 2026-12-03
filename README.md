# Customize Column Width in Blazor DataGrid PDF Export

## Overview

This sample demonstrates how to customize column widths in a PDF document exported from the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). The implementation modifies export output by configuring the `Columns` collection of `PdfExportProperties` before the PDF export operation is executed. This approach allows the exported PDF document to use widths that differ from the widths displayed in the DataGrid UI, ensuring better readability and layout control in generated reports. The sample provides a practical reference for developers who need to adjust exported PDF formatting without affecting the on-screen DataGrid presentation.

## Key Features

- Demonstrates PDF export functionality in the Syncfusion Blazor DataGrid.
- Uses the `PdfExportProperties` class to customize export behavior.
- Configures the `Columns` property of `PdfExportProperties` to modify exported column widths.
- Allows exported PDF columns to use different dimensions than the corresponding DataGrid columns.
- Demonstrates export-time document customization without altering the DataGrid UI layout.
- Provides a reference implementation for tailoring PDF document formatting generated from DataGrid data.

## Prerequisites

- [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to Run the Project

**Visual Studio 2026**

1. Clone or download this repository.
2. Open the project file `Customize_PDFExportedColumn.csproj`.
3. Restore the NuGet packages.
4. Run the project.

**Visual Studio Code**

1. Clone or download this repository.
2. Open the repository folder in Visual Studio Code.
3. Open the integrated terminal and make sure you are in the repository root, where `Customize_PDFExportedColumn.csproj` is located.
4. Restore the project dependencies and run the application:

```shell
dotnet restore
dotnet run
```

5. Open the URL displayed in the terminal after the application starts.

## Project Structure

- `Components/Pages/DataGridFeatures.razor` — renders the Syncfusion DataGrid and executes the PDF export with custom column widths.
- `Components/Layout/` — contains the main layout and navigation menu.
- `Program.cs` — registers Syncfusion Blazor services and configures the Blazor Server pipeline.
- `wwwroot/` — static assets such as styles and images.

The sample uses the Syncfusion Blazor `Fluent 2` theme.

## References

- **Documentation**: [Getting started with Blazor DataGrid in Server App](https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started-with-server-app)
- **PDF export documentation**: [Blazor DataGrid PDF Export](https://help.syncfusion.com/grid-sdk/blazor/data-grid/pdf-export)

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid PDF Export documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/pdf-export

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
