# Data Validation & Tracking Dashboard
Overview:
This project simulates a real-world data entry workflow for processing customer orders.
It demonstrates accurate data intake, automated validation, error detection, and reporting —
core skills for a Data Entry role.

What it includes:
1. Order Entry sheet — data intake log with dropdown validation (Product) and
   numeric validation (Quantity must be a whole number greater than 0).
2. Validation Checks sheet — automated formulas that flag duplicate Order IDs,
   missing/invalid quantities, and malformed email addresses.
3. Dashboard sheet — live KPI summary (total orders, error rate, clean orders) and
   a chart breaking down order volume by product.

Tools used: Microsoft Excel / Google Sheets formulas (COUNTIF, ISBLANK, FIND, IF, ROUND),
data validation rules, conditional formatting, and chart building.

Result: Out of 10 sample order entries, the system automatically flagged 3 records
requiring review (1 duplicate Order ID, 1 missing quantity, 1 invalid email format),
demonstrating a 30% catch rate on deliberately seeded data errors.
