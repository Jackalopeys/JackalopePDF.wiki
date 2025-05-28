# **JackalopePDF**

**JackalopePDF** is a lightweight and developer-friendly PDF report generator library for .NET, designed to create beautifully structured reports without the pain of RDLC or XML templates. Featuring fluent configuration, font customization, smart layout helpers, and grid testing tools — it's a modern .dll that just works.

---

## **Requirements & Compatibility**

This library is built with the following setup and dependencies:

### **🔧 Project Configuration**

* **Target Framework**: .NET Standard 2.0
  Compatible with:

  * .NET Framework 4.6.1 and above
  * .NET Core 2.0 and above
  * .NET 5/6/7/8+

### **📚 Package Dependencies**

* **PDFsharp** — Version 6.2.0
  Used for rendering high-quality PDF documents.

All required packages are included via NuGet.
No additional dependencies are needed to generate PDF output.

### **💡 Compatibility Notes**

* Works in any project that supports .NET Standard 2.0, including:

  * Console Applications
  * Web Applications ([[ASP.NET](http://asp.net/)](http://ASP.NET) Core)
  * Windows Desktop Apps (WinForms, WPF)
  * Cross-platform apps using .NET Core or .NET 6+
* This library **does not require Windows-only APIs**. It is compatible with cross-platform builds unless you explicitly use platform-specific extensions.

---

## **🚀 Quick Start**

// Required namespaces
using PdfSharp;
using PdfSharp.Drawing;
using JackalopePDF;
using JackalopePDF.Enum;

class Program
{
 static void Main()
    {
var builder = new PDFBuilder();
JackalopeHelper.GetReady(); // Required
builder.SetPage(pg =>
{
pg.PageSize = PageSize.A4;
pg.Margin = (0.5, 0.5, 0.5, 0.5);
pg.ReportUnit = ReportUnit.Centimeter;
});
builder.AddPage();
builder.DrawText("Hello PDF World", 3, 3);
builder.ExportToPDF("./output.pdf");
}
}

---

## **Features**

* ✅ Fluent API
* ✅ Auto table layouting with page breaks
* ✅ Page overlays (e.g., header/footer)
* ✅ Zebra striping / Custom summary row
* ✅ Font registration (TH Sarabun ready)
* ✅ .NET Standard 2.0 compatible\\

---

## **JackalopeHelper (Static Class) - Utility Functions**

### **🛠 GetReady()**

**Type**: void
**Required before use**
&#x20;Initializes and registers default fonts (e.g., THSarabunNew in all styles) for PDF rendering.

Call this before generating any PDFs if no fonts have been registered manually.

---

### **🔢 FormatIntComma(string integer)**

**Type**: string
Formats a numeric string with comma separators.

* Input: "10000" → Output: "10,000"

---

### **💰 FormatCurrencyString(object moneys)**

**Type**: string
Formats a numeric value into a currency-style string (comma-separated, 2 decimals).

* Input: "10000" → Output: "10,000.00"
* Returns "" for null or zero values.

---

### **🔄 convertToDouble(object vals)**

**Type**: double
Safely converts a string or object to a double.

* Handles comma-separated values like "1,500" → 1500.0

---

### **✂️ TruncateSmart(string input, double maxWidth, string TruncateSuffix, XFont font)**

**Type**: string
Truncates a string to fit within a specified maxWidth (in points), using font-based width calculation. Adds a suffix (e.g., "...") if the text is too long.

---

### **📏 ConvertToUnit(double cv, ReportUnit \_ReportUnit)**

**Type**: double
Converts a numeric value from the given unit (cm, mm, or inch) into PDF point units for precise layout rendering.

---

### **📐 ConvertFromPoint(double pointValue, ReportUnit reportUnit)**

**Type**: double
Inverse of ConvertToUnit. Converts PDF point units back to user-friendly units like mm, cm, or inch.

---

### **📋 ToDataTable\<T>(this List\<T> items)**

**Type**: DataTable
Extension method for converting any List\<T> into a DataTable. Useful for dynamic data-driven reports.

---

### **🖋️ RegisterFont(params (string path, string name, XFontStyleEx style)\[] fonts)**

**Type**: void
Registers one or more custom fonts by file path, name, and style (normal, bold, italic, etc.).
Used by the internal font resolver during PDF rendering.

**Example:**

JackalopeHelper.RegisterFont(
("Fonts/arial.ttf", "Arial", XFontStyleEx.Regular),
("Fonts/arialbd.ttf", "Arial", XFontStyleEx.Bold),
("Fonts/ariali.ttf", "Arial", XFontStyleEx.Italic),
("Fonts/arialbi.ttf", "Arial", XFontStyleEx.BoldItalic),
("Fonts/THSarabunNew\.ttf", "THSarabunNew", XFontStyleEx.Regular),
("Fonts/THSarabunNew Bold.ttf", "THSarabunNew", XFontStyleEx.Bold),
("Fonts/THSarabunNew Italic.ttf", "THSarabunNew", XFontStyleEx.Italic),
("Fonts/THSarabunNew BoldItalic.ttf", "THSarabunNew", XFontStyleEx.BoldItalic)
);

---

### **🧾 GetVersion()**

**Type**: string
Returns the library’s version string. Adds a "DEMO" tag if used in demo mode.

* Example: "JackalopePDF DEMO v1.0.0"

---

### **📐 SetTable(DataTable datatable, Action\<TableSetting> TableSetting)**

**Type**: void
Applies layout and rendering metadata to a DataTable via a TableSetting object.
Stores the setting inside datatable.ExtendedProperties\["TableSetting"].

Call before generating PDF or Excel output for full styling.

---

### **📏 SetColumn(DataColumn column, Action\<ColumnSetting> ColumnSetting)**

**Type**: void
Applies layout and formatting settings to a single DataColumn using a ColumnSetting object.
Stores the setting inside column.ExtendedProperties\["ColumnSetting"].

Use for per-column customization in both PDF and Excel exports.

---

## **PDFBuilder (Class: PDFBuilder) Public Function Summary**

### **Page and Layout Management**

* **SetGlobalPageOverlay()**: Sets a global overlay (like watermark/header) applied to every page.
* **SetPage(Action\<PageSetting> PageSetting):** Sets the page size (dimensions) by using PageSetting.
* **AddPage():**Adds a new page to the PDF document.
  **\*\*Require AddPage For First Page Before Any Draw\*\***
* **getPageWidth():** Returns the current page's width.
* **getPageHeight():**Returns the current page's height.
* **goToPage(index):** Switches the drawing context to a specific page index.
* **PageNumber:** Return page number.

### **Font Management**

* **SetFont(fontFamily, fontSize, fontStyle, fontColor):** Sets font using specified name, size, font style and font color
* **SetFont(fontFamily, size, style): \*\*Sets font using specified size, font style and font color
* **SetFontFamily(name):** Changes the current font family.
* **SetFontSize(size):**Sets the font size.
* **SetFontColor(color):**Sets the text color.
* **SetFontStyle(style):**Sets the font style (e.g., bold, italic, etc).

### **Drawing Text and Shapes**

* **DrawText(text, x, y):** Draws text at the given coordinates.
* **DrawMultilineText(text, x, y, maxWidth):** Draws multi-line text with constant height range
* **DrawTextCenter(text, y): **Draws text horizontally centered of page
* **DrawLine(x1, y1, x2, y2, color):** Draws a line from point A to point B.
* **DrawRectangle(x, y, width, height, color): **Draws a rectangular border.
* **FillRectangle(x, y, width, height, color):** Draws a filled rectangle.

### **Images and Tables**

* **DrawImage(imagePath, x, y, width, height):** Draws an image at a specified location and size.
* **DrawTable(table, startX, startY):** Renders a DataTable using layout rules (e.g., column width, font, borders).

### **Export and Debug**

* **ExportToPDF(filePath):** Finalizes and exports the built PDF to a file.
* **TestPrint(XAmount, YAmount, Range):** Internal debug/test print function for layout inspection.  

---

## **PageSetting (Class: PageSetting)**

Defines the page configuration for PDF reports, including size, measurement unit, and margins.

* **ReportUnit**: Specifies the measurement unit used for all margins. (e.g., centimeters, inches, points)
* **PageSize**: Specifies the standard paper size to be used (e.g., A4, Letter).
* **MarginLeft, MarginRight, MarginTop, MarginBottom**: Configurable page margins. Automatically converted to the specified **ReportUnit.**
* **Margin**: A helper property to set all four margins at once using a Margin object.\\

---

## **TableSetting (Class: TableSetting)**

### **📏 Layout Settings**

* **RowHeight**: Height of each content row.
* **HeaderHeight**: Height of the header row.
* **MaxRowsPerPage**: Max rows allowed per page before breaking.
* **BreakPageWhenFull**: If true, triggers a page break when max rows per page is reached.

---

### **🖋️ Font & Text Settings**

* **FontSize**: Font size for table content.
* **FontStyle**: Font style (e.g., Regular, Bold) for content.
* **FontColor**: Text color for table content.
* **HeaderFontSize**: Font size for headers (fallbacks to FontSize).
* **HeaderFontStyle**: Style of the header font (fallbacks to FontStyle).
* **HeaderFontColor**: Header text color (fallbacks to FontColor).
* **HeaderAlignment**: Text alignment of the header (Left, Center, Right).
* **FooterFontSize**: Font size for footer (fallbacks to FontSize).
* **FooterFontStyle**: Style of the footer font (fallbacks to FontStyle).\\

---

### **🎨 Color & Styling**

* **BackgroundColor**: Table background color.
* **ZebraColor**: Alternate row background color.
* **EnableZebraStriping**: Enable zebra striping for rows.
* **BorderColor**: Color for cell borders.
* **HeaderBackgroundColor**: Background for header (fallbacks to BackgroundColor).
* **SummaryPageBackgroundColor**: Background for per-page summary rows.
* **GrandTotalBackgroundColor**: Background for final grand total row.
* **SummaryPageFontColor**: Font color for per-page summary row.
* **GrandTotalFontColor**: Font color for final grand total row.\\

---

### **📐 Column & Alignment**

* **ColumnWidths**: Array of width per column.
* **ColumnUnit**: Strategy for column sizing (Auto, Fixed, Percentage).
* **TotalWidthForPercentageUnit**: Fixed total width used when ColumnUnit is set to percentage.
* **HeaderNames**: Custom header text per column.
* **ColumnAlignment**: Alignment for each column (Left, Center, Right).
* **ColumnFormatType**: Data formatting (e.g., Currency, Number) for each column.\\

---

### **📊 Summary Rows**

* **SummaryEachPage**: Show a subtotal at the bottom of each page.
* **IncludeGrandTotal**: Show a final grand total row at the end.
* **PageSummarySettings**: Per-column config for page summary (true = sum, false = blank, string = static text).
* **GrandTotalSettings**: Per-column config for grand total (same logic as above).\\

---

### **✂️ Text Behavior**

* **Truncate**: Truncate text that overflows the cell.
* **TruncateSuffix**: Suffix to append to truncated text (e.g., "...").\\

---

### **📦 Border & Visibility**

* **ShowHeader**: If true, shows the table header.
* **ShowVerticalLines**: Displays vertical lines between columns.
* **ShowOuterBorder**: Draws a border around the entire table.
* **ShowRowLines**: Displays lines between content rows.
* **ShowHeaderTopBorder**: Top line of the header row.
* **ShowHeaderBottomLine**: Bottom line of the header row.
* **ShowFooterTopBorder**: Top line of the footer.
* **ShowFooterBottomBorder**: Bottom line of the footer.

---

## **ColumnSetting (Class: ColumnSetting)**

This class defines per-column settings for rendering PDF or Excel tables. Each column's display, formatting, alignment, and summary behavior can be customized individually. If a property is not explicitly set, it falls back to the corresponding TableSetting.

### **🔑 Properties**

* **HeaderName**
  &#x20;The display name for the column header. Defaults to the value from TableSetting.HeaderNames if not set.
* **HeaderAlignment**
  &#x20;Text alignment for the column header. Defaults to Center or inherited from TableSetting.
* **HeaderBackgroundColor**
  &#x20;Background color of the column header cell. Defaults to transparent or inherited from TableSetting.
* **HeaderFontColor**
  &#x20;Font color of the column header text. Defaults to black or inherited from TableSetting.
* **Width**
  &#x20;Width of the column. Defaults to the value from TableSetting.ColumnWidths or 1 if unspecified.
* **FontStyle**
  &#x20;Font style (e.g., Regular, Bold, Italic) for the data cells in this column. Defaults to value from TableSetting.FontStyle.
* **BackgroundColor**
  &#x20;Background color of the data cells. Defaults to transparent or inherited from TableSetting.
* **FontColor**
  &#x20;Font color of the data cells. Defaults to black or inherited from TableSetting.
* **PageSummaryLabel**
  &#x20;Custom label for the subtotal row at the bottom of the current page for this column. Inherited from TableSetting.PageSummarySettings if not specified.
* **IncludePageSummary**
  &#x20;Whether to include a subtotal for this column at the bottom of each page. Defaults to false unless specified in PageSummarySettings.
* **GrandTotalLabel**
  &#x20;Custom label for the final grand total row across all pages. Inherited from TableSetting.GrandTotalSettings if available.
* **IncludeGrandTotal**
  &#x20;Whether to include this column in the grand total at the end of the report. Defaults to false unless specified in GrandTotalSettings.
* **Alignment**
  &#x20;Text alignment for the content inside data cells. Defaults to Near or inherited from TableSetting.ColumnAlignment.
* **FormatType**
  &#x20;The rendering format for the data (e.g., String, Number, Date). Defaults to String or inherited from TableSetting.ColumnFormatType.

---

## **Enum Reference**

* FormatType: String, Integer, Float
* ReportUnit: Centimeter,Inch,Millimetre,Point,Presentation
* ColumnUnit: Fixed, Percentage, Auto

---

## **License**

* JackalopePDF is a licensed product. One-time purchase, royalty-free.
* No runtime watermark. No subscription.
* Contact us for commercial licensing.\\



























































































































































































































































































































































































