# Sensor Monitor (Simulated) — Phase 1: Interface Definition

## Goal
Define the data contract for a simulated sensor monitoring system: what a sensor reading looks like, what valid values are, and how violations are detected.

## Tools Used
- GitHub (repository hosting and version control)
- Notepad (file authoring)
- CSV / JSON / Markdown formats
- Python 3 (validation script reference in scripts/validate.py)

## Project Contents (inside interface.zip)
Extract `interface.zip` to view:
- `data/` — data dictionary and synthetic sample data (`data-dictionary.csv`, `practice-data.csv`, `mock-input.json`)
- `tests/` — validation template and three test input files (`validation-template.csv`, `t01-normal.json`, `t02-empty.json`, `t03-violation.json`)
- `scripts/` — validation script (`validate.py`)
- `evidence/` — test output logs (`t01_output.txt`, `t02_output.txt`, `t03_output.txt`, `README.txt`)
- `INTERFACE.md` — interface specification

## Interface Summary
- Sensors: voltage (V), current (A), temperature (°C)
- Status values: open, pending, closed
- Alert rule: value > threshold => violation
- Input formats: JSON array (canonical) or CSV

## Steps
1. Defined the data dictionary and interface specification.
2. Prepared synthetic sample data in CSV and JSON formats.
3. Created three validation test cases (T01 normal, T02 empty, T03 violation).
4. Documented expected vs observed results and evidence logs.
5. Packaged all working files into `interface.zip` for submission.

## Assumptions
- Sensors and readings are fictional/practice values.
- Units assumed: voltage in V, current in A, temperature in °C.
- Valid value range 0–100; threshold > 0.
- All sample data is synthetic and contains no real student/customer records.

## Limitations
- Simulated data only; no physical hardware connected.
- Validation evidence logs represent expected outputs; actual script execution pending Python environment.
- Units are assumed and should be confirmed with mentor if required.

## How to reproduce
1. Download and extract `interface.zip`.
2. Open `INTERFACE.md` and `data/data-dictionary.csv`.
3. Run validation reference: `python scripts/validate.py tests/t01-normal.json`
4. Review results in `evidence/`.
