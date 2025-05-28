To generate your first PDF using **JackalopePDF**, follow these 3 steps:

1. **Import the required namespaces**
2. **Call `JackalopeHelper.GetReady()` to initialize default fonts**
3. **Set page configuration and render content**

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

        // 👇 Must call this before rendering any text
        JackalopeHelper.GetReady();

        // Set up page layout
        builder.SetPage(pg =>
        {
            pg.PageSize = PageSize.A4;
            pg.Margin = (0.5, 0.5, 0.5, 0.5);
            pg.ReportUnit = ReportUnit.Centimeter;
        });

        // Add content
        builder.AddPage();
        builder.DrawText("Hello PDF World", 3, 3);

        // Export to file
        builder.ExportToPDF("./output.pdf");
    }
}
```

### ✅ Output:

A simple A4-size PDF with the text `Hello PDF World` at coordinate (3cm, 3cm).

---

### 📌 Tips:

* `JackalopeHelper.GetReady()` is **required** unless you manually register your own fonts.
* Coordinates are in centimeters if `ReportUnit = Centimeter`.
* You must call `AddPage()` before drawing anything.

---

