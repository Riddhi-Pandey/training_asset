# Training Asset Reconciliation System

## Overview

The **Training Asset Reconciliation System** is a Core Python project that automates the validation and reconciliation of training asset records stored in a CSV manifest. It compares the records in the manifest with the actual files available in an asset directory, validates the data, detects inconsistencies, and generates deployment-ready output files along with a detailed reconciliation report.

The project is built entirely using Python's standard library and demonstrates practical applications of file handling, regular expressions, exception handling, recursion, data structures, and modular programming.

---

## Features

* Read and validate CSV manifest files
* Verify required CSV headers
* Validate asset code format using Regular Expressions
* Validate email addresses
* Detect duplicate asset codes
* Validate asset type and day number
* Handle malformed records gracefully
* Compare manifest entries with actual asset files
* Detect missing and orphan files
* Process nested tags using recursion
* Group assets using nested dictionaries
* Generate deployment-ready manifest
* Generate detailed reconciliation report
* Uses only Python standard libraries

---

## Technologies Used

* Python 3
* CSV Module
* OS Module
* Regular Expressions (`re`)
* File Handling
* Custom Exceptions
* Type Hinting
* Lists
* Dictionaries
* Sets
* Tuples
* Lambda Functions
* Recursion

---

## Project Structure

```
TrainingAssetReconciliation/
│
├── training_asset.py
├── assets_manifest.csv
├── assets/
│   ├── main.css
│   ├── profile.png
│   ├── students.csv
│   └── orphan_photo.jpg
│
├── deployment_ready_manifest.csv
├── reconciliation_report.txt

```

---

## Workflow

1. Read the CSV manifest.
2. Validate the CSV headers.
3. Validate every asset record.
4. Detect duplicate asset codes.
5. Verify email and asset code formats.
6. Compare manifest files with the asset directory.
7. Identify missing and orphan files.
8. Group valid assets.
9. Generate deployment-ready manifest.
10. Generate reconciliation report.

---

## Validation Rules

The system validates:

* Required CSV headers
* Asset code format (`A-001`)
* Valid email addresses
* Allowed asset types
* Day number (1–40)
* Duplicate asset codes
* Missing files
* Orphan files

---

## Output Files

### deployment_ready_manifest.csv

Contains only valid asset records that are present in the assets directory.

### reconciliation_report.txt

Contains:

* Total processed rows
* Valid assets
* Duplicate asset codes
* Validation errors
* Missing files
* Orphan files
* Warning logs
* Error logs

---

## Python Concepts Demonstrated

* Functions
* Modules
* File Handling
* CSV Processing
* Exception Handling
* Custom Exceptions
* Regular Expressions
* Recursion
* Lambda Expressions
* Sorting
* Set Operations
* Dictionary Operations
* Nested Dictionaries
* Type Hinting

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/training-asset-reconciliation.git
```

2. Navigate to the project directory.

```bash
cd training-asset-reconciliation
```

3. Run the project.

```bash
python training_asset.py
```

---

## Expected Output

The program generates:

* `deployment_ready_manifest.csv`
* `reconciliation_report.txt`

and displays a success message in the terminal after processing.

---

## Learning Outcomes

This project demonstrates how Core Python can be used to solve real-world data validation and reconciliation problems. It showcases best practices in modular programming, structured validation, file management, and report generation without relying on external libraries.

---

## Author

**Riddhi Pandey**

Core Python Project – Training Asset Reconciliation System
