\# Debug Notes – Shop Billing



\## Bug 1 – NullReferenceException

\- Faulty line: `coupon.ToUpper()`

\- Cause: The coupon can be null.

\- Fix: Used the null-conditional operator `coupon?.ToUpper()`.



\## Bug 2 – Incorrect subtotal

\- Faulty line: `int i = 1`

\- Cause: The first item in the list was skipped.

\- Fix: Changed the starting index to 0.



\## Bug 3 – Discount eligibility

\- Faulty line: `subtotal > 1000`

\- Cause: Customers with a subtotal of exactly 1000 were excluded.

\- Fix: Changed the comparison to `subtotal >= 1000`.



\## Bug 4 – Integer division

\- Faulty line: `10 / 100`

\- Cause: Integer division returned zero.

\- Fix: Changed the expression to `10m / 100m`.



\## Bug 5 – Incorrect GST

\- Faulty line: `decimal gst = subtotal \* 0.18m;`

\- Cause: GST was calculated before applying the discount.

\- Fix: Calculated GST using `(subtotal - discount) \* 0.18m`.



\## Copilot verification



Copilot explained that \[insert Copilot's actual explanation of the exception].



I verified its explanation using \[insert your actual breakpoint and Watch panel observations].

