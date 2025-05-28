## 🛠 JackalopeHelper – Utility Functions

### 🔹 `GetReady()`

**Type:** `void`
**Required** — Registers default fonts (e.g., THSarabunNew in all styles).
📌 **Call before rendering** if no custom fonts are registered.

---

### 🔹 `RegisterFont(params (string path, string name, XFontStyleEx style)[] fonts)`

**Type:** `void`
Registers custom fonts for use in PDF rendering.

**Example:**

```csharp
JackalopeHelper.RegisterFont(
  ("Fonts/arial.ttf", "Arial", XFontStyleEx.Regular),
  ("Fonts/arialbd.ttf", "Arial", XFontStyleEx.Bold),
  ("Fonts/ariali.ttf", "Arial", XFontStyleEx.Italic),
  ("Fonts/arialbi.ttf", "Arial", XFontStyleEx.BoldItalic),
  ("Fonts/THSarabunNew.ttf", "THSarabunNew", XFontStyleEx.Regular),
  ("Fonts/THSarabunNew Bold.ttf", "THSarabunNew", XFontStyleEx.Bold),
  ...
);
```

---

### 📏 Unit Conversion

#### 🔹 `ConvertToUnit(double val, ReportUnit unit)`

Converts from cm/mm/inch → point.

#### 🔹 `ConvertFromPoint(double point, ReportUnit unit)`

Converts from point → cm/mm/inch.

---

### 📋 Data Helpers

#### 🔹 `ToDataTable<T>(List<T> items)`

Converts any list into a `DataTable`.
Useful for binding directly to a PDF table.

---

### 💬 String & Format Utilities

#### 🔹 `FormatIntComma(string num)`

Formats number with commas.
→ `"10000"` → `"10,000"`

#### 🔹 `FormatCurrencyString(object money)`

Formats value into currency format.
→ `"10000"` → `"10,000.00"`

#### 🔹 `convertToDouble(object val)`

Safely parses numeric strings.
→ `"1,500"` → `1500.0`

---

### ✂️ Text & Layout

#### 🔹 `TruncateSmart(string input, double maxWidth, string suffix, XFont font)`

Truncates string based on font width, appends suffix if needed.
→ `"Hello World"` → `"Hel..."`

---

### 📦 Table Metadata Utilities

#### 🔹 `SetTable(DataTable, Action<TableSetting>)`

Applies layout settings (font, color, alignment) to a table.
Used before rendering.

#### 🔹 `SetColumn(DataColumn, Action<ColumnSetting>)`

Applies layout per column (header name, color, width, format).

---

### 🧾 `GetVersion()`

Returns library version.
Shows `"JackalopePDF DEMO v1.0.0"` if demo mode is active.
