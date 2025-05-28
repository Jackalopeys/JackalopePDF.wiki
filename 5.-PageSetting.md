Defines global page layout for PDF output, including size, margins, and measurement units. Should be configured before adding pages or drawing content.

## 🔧 Properties

* **`ReportUnit`** – Unit of measurement used for margins and dimensions (e.g., `Centimeter`, `Inch`, `Point`)
* **`PageSize`** – Paper size, such as `A4`, `Letter`, or custom
* **`MarginLeft`, `MarginRight`, `MarginTop`, `MarginBottom`** – Individual margin settings
* **`Margin`** – Optional shortcut to set all margins at once (takes a `Margin` object)