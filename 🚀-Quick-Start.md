```csharp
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
```
