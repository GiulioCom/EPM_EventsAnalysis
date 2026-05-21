# EPM Lean Analyzer

A lightning-fast, zero-dependency, pure client-side dashboard for analyzing CyberArk Endpoint Privilege Manager (EPM) telemetry and event logs. 

EPM Lean Analyzer is designed for security auditors and system administrators who need to quickly transform massive EPM CSV exports into actionable insights without the overhead of spinning up databases, installing Python libraries, or sending sensitive telemetry to a third-party backend.

## 🚀 Key Features

* **Zero-Backend Architecture:** 100% of the data processing happens in your browser's RAM. Your sensitive EPM telemetry never leaves your local machine, ensuring strict compliance and data privacy.
* **Robust Custom Date Parsing:** Built with a custom C-style string parser that mathematically intercepts and standardizes corrupted or mixed date formats (e.g., standardizing localized European `DD/MM/YYYY` alongside ISO `YYYY-MM-DD`).
* **Dual-Metric Velocity Tracking:** Solves the "Single-Point Paradox" by tracking both a user's **Global Daily Average** (overall footprint) and **Active Daily Average** (burst intensity on days they are actually working).
* **Cross-Tabulation Heatmaps:** Dynamically generates a 2D matrix comparing your Top 5 Departments against their Top Applications to instantly visualize *why* specific teams are generating high event volumes.
* **Instant CSV Exporting:** Bypasses HTML scraping to dump filtered State-Machine data directly into memory Blobs, allowing you to instantly download pristine, defensively-escaped CSVs of any filtered subset.
* **Fluid Layout:** Built with pure CSS Flexbox and dynamically generated DOM components to scale beautifully from small laptop screens to ultrawide 4K monitors.

## 🛠️ Installation

Because EPM Lean Analyzer is built with pure Vanilla JS and HTML5, there is absolutely nothing to install, compile, or host.

1. Clone or download this repository.
2. Double-click the `index.html` file to open it in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Start analyzing.

## 📊 Usage Instructions

The dashboard operates on two data intakes:

1. **EPM Events CSV (Required):** Your raw export from CyberArk EPM. 
2. **User Roles CSV (Optional):** An enrichment file that maps user accounts to specific Departments/Roles to unlock Headcount, Role Risk, and Heatmap analytics.

Once the files are selected, the JavaScript engine instantly parses the data, mathematically amortizes the timeframes, categorizes user risk levels, and draws the dashboard.

### Expected Data Schema

To ensure the engine maps your data correctly, ensure your exported CSVs contain the following headers (case-insensitive partial matches are supported):

**1. Events CSV:**
* `File Name`
* `User Name`
* `Event Type` (Engine specifically targets `ElevationRequest` and `Trust`)
* `Publisher`
* `Last Event Date`
* `Display Name`
* `Company`
* `File Description`
* `Product Name`
* `Event Count`

**2. Roles CSV (Optional):**
* `NTNET Account` (Matches against `User Name` in the events file)
* `Population Type` (e.g., Technical vs. Non-Technical)
* `Role Name (Owner)` (The department or team grouping)

## 🧠 Under the Hood

EPM Lean Analyzer uses advanced client-side memory management to handle large datasets without freezing the browser:
* **Infinite Scrolling:** Data tables only render the DOM nodes currently visible on the screen, managed by a lightweight state machine.
* **HSL Dynamic Palettes:** Chart colors are generated mathematically using Hue, Saturation, and Lightness constraints to guarantee high-contrast, visually accessible pastel palettes regardless of how many departments are added.
* **Garbage Collection:** Memory is strictly managed; file blobs and large mapping arrays are revoked and cleared when no longer needed.
