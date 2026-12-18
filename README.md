# Before billing

Open index.html directly. It contains the artwork, font, CSS, data and JavaScript. No build, server, account or API key is needed. The two source links open Gradient’s site.

## What is real

The previous report reproduces the three records from [Gradient’s sample CSV](https://support.meetgradient.com/hubfs/Sample%20CSV.csv). ABC Engineering has a quantity of 2 for Exchange Online. In [Creating and Managing File Import Profiles, step 2](https://support.meetgradient.com/create-import-profile), Gradient says “We cannot import 0 values, and so they are removed from the import when we upload it.”

The illustrated next reports are examples. They change just that Exchange Online entry to zero, absent or one. Removing zero rows from the first leaves the same two entries as the second. The dotted gap is a visual annotation. The preview models only that removal rule. It makes no prediction about previous dashboard data, mapping, cancellations, invoices or customer charges.

## Example value

The price starts at a hypothetical $12.50 per license. Edit it in dollars from 0 through 9999.99, with up to two decimal places. The calculation uses whole cents. At stake means the value of the change to verify. When the row is missing, both previous licenses are in question and the new count stays unknown. The example price applies only to the illustration.

To check the calculation, enter 10.07. Both **0 licenses** and **Missing row** should show $20.14 and the same two import lines. The flamingo carries a reported zero in one case and a question mark in the other. **1 license** should show $10.07 and restore the Exchange Online line. Entering 10.075 should clear the amount until the price is corrected.

## Compare local CSVs

Paste two reports. Each requires the three sample headers, in any order, then at least one data row. Use comma separators, double quotes around values containing commas, and double any literal quotes inside quoted values. Each report is limited to 500,000 characters. Names must be nonempty, single-line and free of surrounding spaces. Counts use nonnegative whole numbers in JavaScript’s safe integer range.

Pairs match on exact client and product, including case. A renamed client can produce a missing pair and a new pair. Duplicate pairs are rejected because the demo has no SKU or aggregation configuration. Review the underlying data before combining those lines. Blank counts are rejected. A zero in the next report always warrants review, even if the previous count was zero. Unchanged positive counts can be revealed with Show all.

Comparison happens in memory. Closing the dialog keeps edits for the session. Use current example replaces both inputs. No report is sent to Gradient or written to app storage.

The original illustrations are inline SVG. The embedded Plus Jakarta Sans font includes its SIL Open Font License in the HTML.

Pasted reports use the same editable example unit price for each product. An absent row shows the prior amount to verify. A new row has no prior price comparison. Amounts that risk losing cents are omitted.
