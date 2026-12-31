## Verified output
## Bugs fixed: 5 out of 5

I ran all three sample bills on `main`. The results matched the expected output, and the app exited with code 0.

| Bill | Subtotal | Discount | Total |
| --- | ---: | ---: | ---: |
| Bill 1 | 1600.00 | 0.00 | 1888.00 |
| Bill 2 | 1000.00 | 100.00 | 1062.00 |
| Bill 3 | 50.00 | 0.00 | 59.00 |

## Bugs fixed

| Problem | Fix |
| --- | --- |
| A missing coupon crashed the app. | Used `coupon?.ToUpper()` to handle bills without a coupon. |
| The subtotal skipped the first item. | Started the loop at index `0` instead of `1`. |
| Bills worth exactly 1000 didn't qualify for the discount. | Changed the threshold to `subtotal >= 1000`. |
| The 10% discount came out as zero. | Used `subtotal * 10 / 100` to avoid integer division. |
| GST was charged on the full subtotal. | Applied 18% GST to the amount left after the discount. |

[Read the debugging notes and Copilot check](DEBUG_NOTES.md)
