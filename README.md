# Github repo link
https://github.com/UdulaAUN/Playwright-automation-2.git



# IT23156456

This project contains a Python automation script that uses Playwright and OpenPyXL to run frontend test cases from an Excel workbook, compare the captured output against expected results, and write the actual output and status back into the sheet.

## Files

- `IT23156456.py` - main automation script
- `IT23156456.xlsx` - default workbook used by the script

## Requirements

- Python 3.10 or later
- Google Chrome or Chromium available through Playwright
- Python packages:
  - `playwright`
  - `openpyxl`

Install the packages with:

```bash
pip install playwright openpyxl
playwright install
```

## What the Script Does

- Opens the target frontend URL in Playwright
- Reads Singlish input values from the Excel file
- Sends each input to the translator UI
- Captures the translated output
- Writes the actual output and pass/fail status back to the workbook

## Default Inputs

The script expects these defaults unless you override them with command-line arguments:

- Excel file: `IT23156456.xlsx`
- Sheet name: `Test Cases`
- Frontend URL: `https://www.pixelssuite.com/chat-translator`
- Input column: `Input`
- Expected output column: `Expected output`
- Actual output column: `Actual output`
- Status column: `Status`

## How to Run

From this folder, run:

```bash
python IT23156456.py
```

To run in headless mode:

```bash
python IT23156456.py --headless
```

## Useful Options

- `--excel` - path to the input workbook
- `--sheet` - worksheet name
- `--url` - frontend URL to test
- `--output` - output workbook path
- `--wait-ms` - wait time after submitting input
- `--retries` - number of output checks
- `--type-delay-ms` - typing delay between keystrokes
- `--headless` - run without opening a visible browser

Example:

```bash
python IT23156456.py --excel IT23156456.xlsx --output results.xlsx --headless
```

## Output

The script updates the workbook with:

- actual translated output
- status values such as `PASS`, `FAIL`, `COLLECTED`, or `UI Error`

If no separate output file is provided, the input workbook is updated directly.
