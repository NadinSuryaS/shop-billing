# ShopBilling debug notes

## 1. Missing coupon — GetDiscount, line 17

Bill 1 crashed with a `NullReferenceException` because `coupon` was `null` and the code called `coupon.ToUpper()`. I changed it to `coupon?.ToUpper()` so a bill without a coupon gets zero discount instead of crashing.

## 2. First item skipped — GetSubtotal, line 8

Watch showed `i = 1`, `items[0].Name = "Keyboard"` and `items[i].Name = "Mouse"`. The loop skipped the keyboard, so Bill 1 showed a subtotal of 800 instead of 1600. I changed the starting index from `i = 1` to `i = 0`.

## 3. Discount threshold — GetDiscount, line 17

Bill 2 had a valid coupon and a subtotal of exactly 1000. The condition `subtotal > 1000` was false, so the debugger skipped the discount calculation and reached `return 0;`. I changed the condition to `subtotal >= 1000`. Bill 2 now qualified, but the next bug still made the discount zero.

## 4. Integer division — GetDiscount, line 19

Watch showed that `10 / 100` was an `int` with a value of 0. C# dropped the fractional part because both numbers were integers. I changed `subtotal * (10 / 100)` to `subtotal * 10 / 100` so the calculation uses the decimal subtotal first. Bill 2 then received a discount of 100.

## 5. GST calculated before the discount — GetTotal, line 26

Watch showed `gst = 180.00`, but `(subtotal - discount) * 0.18m` gave `162.00`. The code charged GST on the full subtotal instead of the amount after the discount. I calculated `taxable = subtotal - discount`, then `gst = taxable * 0.18m`, and returned `taxable + gst`.

## Copilot check

GitHub Copilot explained that Bill 1 crashed because `coupon.ToUpper()` tried to call a method on a null value. I set a breakpoint on line 17 of `GetDiscount` and confirmed in Watch 1 that `coupon` was `null` for Bill 1.

## Final test

I ran the app after all five fixes. The output matched the expected results, and the app exited with code 0.

| Bill | Subtotal | Discount | Total |
| --- | ---: | ---: | ---: |
| 1 | 1600.00 | 0.00 | 1888.00 |
| 2 | 1000.00 | 100.00 | 1062.00 |
| 3 | 50.00 | 0.00 | 59.00 |