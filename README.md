# Daily Revenue Report (TDS GA6 Q2)

This repository contains the extracted whole-dollar daily revenue values for all 12 dates (`D01`–`D12`) from the interactive bar chart in GA6 Question 2 ("The chart without a CSV").

## Files

- `report.json` — Structured JSON report mapping the `assignment` ID (`513af5deadf16d4885605d44`) and all 12 date codes (`D01`–`D12`) to exact whole-dollar integers.
- `extract.txt` — Reproducible instructions and Python script for opening the chart in an authenticated browser session, decoding the 5×7 bitmap PNG digits, and cross-verifying values against chart buckets.

## Verification

Every value was decoded deterministically from its exact 96×33 (3×3-scaled 5×7 monospaced) PNG bitmap, visually inspected on an upscaled contact sheet, and cross-checked against its plotted bar bucket (`round(value / 5000) == bucket`).
