# README.md



\# Sensor Monitor (Simulated) — Phase 1: Interface Definition



\## Goal

Define the data contract for a simulated sensor monitoring system:

what a sensor reading looks like, what valid values are, and how

violations are detected.



\## Contents

\- data/data-dictionary.csv — field definitions

\- data/practice-data.csv — 24 sample records (CSV)

\- data/mock-input.json — same 24 records (JSON)

\- tests/validation-template.csv — T01/T02/T03 test cases

\- scripts/validate.py — schema + threshold validation

\- evidence/ — actual test run outputs



\## Interface summary

\- Sensors: voltage, current, temperature

\- Status: open, pending, closed

\- Alert rule: value > threshold => violation

\- Format: JSON array (canonical) or CSV



\## How to run

python scripts/validate.py tests/t01-normal.json

