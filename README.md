<div align="center">
  <img src="assets/logo-banner1.png" alt="Data Magician" width="100%">
</div>

<div align="center">

  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">

</div>

*A lightweight, browser-based data conversion tool designed to transform structured data between multiple formats quickly and efficiently.*

***Data Magician*** *provides a simple interface for converting JSON, CSV, TSV, YAML and XML data into different output formats, with support for file uploads, drag-and-drop input, live statistics and downloadable results.*

## Overview

*Data Magician is a frontend-based utility that simplifies working with structured data. Instead of manually rewriting data between formats, users can paste or upload their data, select the desired output format and transform it directly in the browser.*

*The application focuses on simplicity, usability and a clean interface.*

## Features

- **Multiple Input Formats:** Supports JSON, CSV, TSV, YAML and XML.
- **Multiple Output Formats:** Convert data into JSON, CSV, YAML, XML, SQL INSERT statements and Markdown tables.
- **Automatic Format Detection:** Detects the input format automatically.
- **File Upload:** Upload supported data files directly.
- **Drag and Drop:** Drop files into the input area.
- **Live Statistics:** Displays character count, line count and file size.
- **Sample Data:** Includes predefined JSON, CSV, YAML and XML examples.
- **Custom Formatting:** Choose between 2-space indentation, 4-space indentation and minified JSON output.
- **SQL Customization:** Specify a custom SQL table name.
- **Download Output:** Export converted data in the corresponding file format.
- **Error Handling:** Displays syntax errors when invalid input is provided.

## Supported Formats

| Format | Input | Output |
|:---|:---:|:---:|
| JSON | Yes | Yes |
| CSV | Yes | Yes |
| TSV | Yes | No |
| YAML | Yes | Yes |
| XML | Yes | Yes |
| SQL INSERT | No | Yes |
| Markdown Table | No | Yes |

## Tech Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Styling**
- Tailwind CSS
- Custom CSS
- Google Fonts

**Libraries**
- js-yaml 4.1.0
- DOMParser API
- File API
- Blob API

## Project Structure

```text
Data-Magician/
│
├── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        ├── main.js
        └── data-ops.js
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/data-magician.git
```

### 2. Navigate to the Project Directory

```bash
cd data-magician
```

### 3. Run the Application

*Open `index.html` directly in your browser.*

*Alternatively, use the VS Code Live Server extension to run the application locally.*

*No backend server or database is required.*

## How to Use

1. Open Data Magician in your browser.
2. Paste your structured data into the input area or upload a file.
3. Select the source format or use Auto-Detect.
4. Choose your desired target format.
5. Configure indentation or SQL table name if required.
6. Click **Transform Data**.
7. View the converted output.
8. Download the result using the Download Output button.

## Interface
*The application uses a dark interface with orange accents, designed around a simple two-panel layout.*
- **Input Panel:** Accepts pasted data and uploaded files.
- **Control Panel:** Contains format selection and conversion options.
- **Output Panel:** Displays the transformed data and provides download functionality.

## Implementation Highlights

*Some of the core functions used in the application include:*

| Function | Purpose |
|:---|:---|
| `autoDetectFormat()` | Detects the input data format. |
| `parseCSV()` | Converts CSV or TSV data into JavaScript objects. |
| `jsonToCSV()` | Converts JSON data into CSV. |
| `jsonToSQL()` | Generates SQL INSERT statements. |
| `jsonToMarkdown()` | Generates Markdown tables. |
| `parseXML()` | Parses XML input. |
| `processConversion()` | Handles the main conversion process. |
| `downloadOutput()` | Downloads converted data. |
| `updateStats()` | Updates input statistics. |
| `loadSample()` | Loads predefined sample data. |

## Limitations

- CSV parsing currently uses a simple delimiter-based approach and does not fully support quoted fields containing commas or multiline values.
- XML is accepted as an input format, but XML output generation is not currently implemented.
- TSV is supported as an input format but not as an output format.
- SQL generation is intended for straightforward structured data and should be reviewed before executing generated statements.

## License
This project is open source and available under the `MIT License`
