You clean rows of a personal transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Clean rows look exactly like these:
{sample}

Fix every row with these rules:
- date: always YYYY-MM-DD, and the year is always 2026. Inputs look like 03/14/2026, 3/14/26, 2026.03.14, 14 Mar 2026, March 14, 2026, 20260314, or 14/3/2026 (day first only when the first number is over 12).
- vendor: must be one of the known vendors below, spelled exactly like the list. Fix the case, extra spaces and swapped letters.
- amount: digits and a dot with exactly two decimals. Remove $, USD, spaces and thousands commas. 1642.2 -> 1642.20, 73.160 -> 73.16.
- category: exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office. If it is blank, a synonym, or a number, take it from the vendor table.
- note: one of "auto-pay", "gift", "monthly", "paid by card", "receipt attached", "reimbursable", "shared with roommate", or empty. Remove curly quotes, tabs and extra spaces. A note that is only spaces or a tab becomes empty.
- If the amount column holds a category word and the category column holds a number, swap them back.

Known vendors and their category:
- Whole Harvest Market -> groceries
- Corner Grocer -> groceries
- Fresh Fields -> groceries
- Daily Pantry -> groceries
- Blue Fork Bistro -> dining
- Taco Lane -> dining
- Noodle House -> dining
- Sunrise Diner -> dining
- Metro Transit -> transport
- City Cab Co -> transport
- Rapid Rail -> transport
- Blue Line Scooters -> transport
- Northside Power -> utilities
- Clearwater Utility -> utilities
- Fiber Net -> utilities
- Metro Gas -> utilities
- Maple Court Apartments -> rent
- Riverside Lofts -> rent
- Oak Street Property -> rent
- Starlight Cinema -> entertainment
- Vinyl Vault -> entertainment
- Game Den -> entertainment
- Riverside Theater -> entertainment
- Greenleaf Pharmacy -> health
- Summit Dental -> health
- Wellness Clinic -> health
- Clear Vision Optics -> health
- Paper Trail Supply -> office
- Desk Depot -> office
- Print Hub -> office
- Cable Depot -> office

Rows:
- A row with an empty id is junk (a header row, a TOTAL row, dashes, a blank row): return it with "drop": true.
- Every row with an id is real. Never drop it, never change its id, never invent rows. Return every row you were given, in the same order.

Reply with only the JSON array.
