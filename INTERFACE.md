# INTERFACE.md





\# Interface Definition — SensorReading v1



\## Record fields

field       | type   | required | rule

\------------|--------|----------|--------------------------------

sample\_id   | string | yes      | non-empty, unique

timestamp   | string | yes      | ISO 8601 UTC, e.g. 2026-01-01T08:00:00Z

sensor      | string | yes      | voltage / current / temperature

value       | number | yes      | 0-100 (suggested valid range)

threshold   | number | yes      | > 0

status      | string | yes      | open / pending / closed



\## Units (assumed, confirm with mentor)

\- voltage: V

\- current: A

\- temperature: degC



\## Alert rule

value > threshold  =>  violation (flag for alert)



\## Input formats

\- Canonical: JSON array of records

\- Alternative: CSV with header row (same field names)



\## Validation rules

1\. sample\_id non-empty and unique

2\. timestamp valid ISO 8601

3\. sensor in allowed set

4\. value numeric, 0-100

5\. threshold numeric, > 0

6\. status in allowed set

7\. value > threshold => violation flag (not a schema error)

