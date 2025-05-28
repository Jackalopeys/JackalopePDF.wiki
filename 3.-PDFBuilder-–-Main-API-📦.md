
### 🗂 **Page and Layout Management**

* **SetGlobalPageOverlay()**
   Sets a global overlay (e.g., watermark or header) that will appear on every page.

* **SetPage(Action\<PageSetting> config)**
   Configures page size, margin, and units via `PageSetting`.

* **AddPage()**
   Adds a new page to the document.
   **⚠️ Required before any drawing operations.**

* **goToPage(int index)**
   Switches the drawing context to a specific page.

* **getPageWidth()** / **getPageHeight()**
   Returns current page’s width or height.

* **PageNumber**
   Returns the current page number.

---

### 🖋 **Font Management**

* **SetFont(string family, double size, XFontStyleEx style, XColor color)**
   Sets all font parameters in one call.

* **SetFontFamily(string name)**
   Changes the current font family.

* **SetFontSize(double size)**
   Changes font size.

* **SetFontColor(XColor color)**
   Sets the current font color.

* **SetFontStyle(XFontStyleEx style)**
   Changes the current font style (e.g., Bold, Italic).

---

### ✏️ **Drawing Text and Shapes**

* **DrawText(string text, double x, double y)**
   Draws text at specified coordinates.

* **DrawMultilineText(string text, double x, double y, double maxWidth)**
   Wraps and draws text across multiple lines within `maxWidth`.

* **DrawTextCenter(string text, double y)**
   Draws text horizontally centered at a given Y-position.

* **DrawLine(x1, y1, x2, y2, XColor color)**
   Draws a straight line.

* **DrawRectangle(x, y, width, height, XColor color)**
   Draws a rectangle border.

* **FillRectangle(x, y, width, height, XColor color)**
   Draws a filled rectangle.

---

### 🖼️ **Images and Tables**

* **DrawImage(string imagePath, x, y, width, height)**
   Draws an image at given location and dimensions.

* **DrawTable(DataTable table, startX, startY)**
   Renders a styled table using settings from `SetTable()` and `SetColumn()`.

---

### 📤 **Export and Debug**

* **ExportToPDF(string filePath)**
   Exports the final PDF document.

* **TestPrint(double columns, double rows, double spacing)**
   Debug tool to print grid lines for layout calibration.

