# 3. Valuation

Citations in brackets are listed in `sources.md`. Dollars are millions except per-share figures.

## 3.0 Situational context

The value is Union Pacific on its own, at 4 December 2026. The price being tested is $301.96 [8]. It is the market value of the shares, $179,439,855,615, divided by 594,250,416 shares. The enterprise value on the same row is $207,465,855,615. Ten percent of the share price is $30.20, so a result below $271.76 or above $332.16 has to be rebuilt from the files before it is treated as the conclusion.

Norfolk Southern is not in either price. The merger is a separate layer, in section 3.4, after both methods.

## 3.1 Financial foundation

Both methods use the same bridge from the business to one share:

Enterprise value − net debt = value of the shares

Value of the shares / 594,250,416 = price per share

Net debt is $28,026 million [8] [14]. It is the enterprise value on the stock chart minus the market value of the shares. The quarterly balance sheet at 30 September 2026 shows the same figure: total debt of $31,112 million minus cash and short-term investments of $3,086 million.

### 3.1.1 Standalone baseline

Section 2 has the income statement and balance sheet for 2023, 2024, and 2025, and the three reported quarters of 2026. The baseline for both methods is Union Pacific on its own. The latest balance sheet is 30 September 2026 [14]. The operating figures are the twelve months ended that day [15].

| | Twelve months ended 30 September 2026 |
|---|---:|
| Revenue | 26,363 |
| EBITDA, Key Stats | 13,281 |
| EBITDA, trading-comps sheet | 13,604 |
| Operating income | 10,743 |
| Net income | 7,618 |
| Diluted earnings per share | $12.821 |
| Total debt | 31,112 |
| Cash and short-term investments | 3,086 |
| Net debt | 28,026 |

The Key Stats EBITDA of $13,281 million is operating income plus depreciation on the income statement. The trading-comps sheet prints $13,604 million. That figure includes equity income, and it is the denominator behind the sheet’s own 15.27 times multiple: enterprise value of $207,466 million divided by $13,604 million. Section 3.3 uses $13,604 million so the peer multiples and Union Pacific’s own multiple sit on the same basis [13] [15].

![Union Pacific month-end share price at 4 December 2026](3_UNP_Price.png)

The line is the month-end price from 31 December 2025 through 30 November 2026 [8]. Each point is that row’s market value divided by that row’s shares. The low is $231.32 on 31 December 2025. The high is $304.00 on 30 October 2026. The June close is $272.00 and the September close is $272.13. From 30 June 2026, every close in the file is inside the band of $271.76 to $332.16. The dashed line is the 4 December price, $301.96. The blue line is the comparables price, $316.25. The green line is the equal-weight average of the two methods, $327.97. The cash-flow price, $339.69, is above the band. The file is monthly.

**In short.** The stock went from $231.32 at the end of 2025 to $301.96. That price already sits beside the peer value of $316.25. The line is the path the shares took.

At the $301.96 price, the trading-comps sheet prints Union Pacific’s own last-twelve-months enterprise value at 15.27 times EBITDA and 7.88 times revenue. Trailing price to earnings on that sheet is 23.55 times [13]. Those are the company’s own multiples. Section 3.3 applies the peer median.

### 3.1.2 Consensus estimates

Reported 2025 and the consensus means through 2028 are the figures in section 2 [7] [12]. The 2026–2028 earnings per share are the normalized means. The 2025 earnings per share are as reported.

| | 2025 | 2026E | 2027E | 2028E |
|---|---:|---:|---:|---:|
| Revenue | 24,510 | 27,396 | 28,966 | 30,210 |
| EBITDA | 12,438 | 13,683 | 14,759 | 15,739 |
| Operating income | 9,973 | 11,021 | 12,034 | 12,935 |
| Diluted earnings per share | $11.98 | $13.17 | $14.39 | $15.70 |

The cash-flow method uses the unrounded consensus means for 2027 and 2028 [12]. For 2026 it uses only the fourth-quarter consensus means. Net debt of $28,026 million is measured at 30 September 2026 [14]. The cash flows of the first three quarters are already in that balance. Discounting a full-year 2026 cash flow would count those nine months twice.

Unlevered free cash flow is the cash flow before interest:

Operating income × (1 − tax rate) + depreciation − capital spending

Working capital does not change, for the reason in section 2. The 2026 tax rate in the table is the full-year consensus rate of 23.11%, applied to the fourth-quarter operating-income mean, so the capital structure stays on one tax rate.

| | 2026 Q4 | 2027 | 2028 |
|---|---:|---:|---:|
| Operating income | 2,793.10 | 12,033.63 | 12,935.01 |
| Tax rate | 23.11% | 23.54% | 23.50% |
| Operating income after tax | 2,147.61 | 9,200.91 | 9,895.28 |
| Depreciation | 647.45 | 2,648.60 | 2,736.67 |
| Capital spending | 693.50 | 3,574.35 | 3,776.61 |
| Unlevered free cash flow | 2,101.56 | 8,275.16 | 8,855.34 |

## 3.2 Method 1 — Discounted cash flow

The cash flows are discounted at the weighted average cost of capital, and the value at the end of 2028 is an exit multiple. The unlevered cash flow keeps the forecast independent of the capital structure. The pending acquisition would change the debt and the share count. Those changes belong in the merger layer, not in this cash flow.

The cost of equity is the risk-free rate plus beta times the equity premium:

3.95% + 0.85 × 4.46% = 7.741%

The 3.95% rate and the 4.46% premium are on page 7 of the valuation file [13]. The 0.85 beta is the last row of the stock-chart study, five years of monthly prices against the S&P 500 [8]. Page 7 also prints an adjusted beta of 0.50, a cost of equity of 6.17%, and a WACC of 5.71%. Those three figures use the 0.50 beta. This valuation uses 0.85.

The pretax cost of debt is 4.1%, the 2025 weighted-average interest rate on long-term debt [15]. The after-tax cost uses the 2026 consensus tax rate, because the capital structure is measured now:

4.1% × (1 − 23.11%) = 3.153%

The weights are market value. Equity is $179,439.86 million [8]. Debt is $31,112 million, the total debt at 30 September 2026 [14]. Cash is not in the weights. It is removed when net debt is subtracted at the end.

| | Amount | Weight | After-tax cost | Weighted |
|---|---:|---:|---:|---:|
| Equity | 179,439.86 | 85.224% | 7.741% | 6.597% |
| Debt | 31,112 | 14.776% | 3.153% | 0.466% |
| WACC | 210,551.86 | 100% | | 7.063% |

**In short.** Shareholders fund about 85% of the business and require 7.741%. Lenders fund the rest at 3.153% after tax. The blend, 7.063%, is the hurdle that turns future cash into a price today.

The valuation date is 4 December 2026. Each cash flow is placed at the fiscal year-end and discounted from that date. Year-end 2026 is 27 days away, year-end 2027 is 392 days away, and year-end 2028 is 758 days away. The year 2028 has a leap day. Dividing by 365.25 puts the cash flows 0.074, 1.073, and 2.075 years out. The discount factor is 1 / (1.07063) raised to that power.

| | 2026 Q4 | 2027 | 2028 |
|---|---:|---:|---:|
| Unlevered free cash flow | 2,101.56 | 8,275.16 | 8,855.34 |
| Years from 4 December 2026 | 0.074 | 1.073 | 2.075 |
| Discount factor | 0.9950 | 0.9294 | 0.8679 |
| Present value | 2,091 | 7,691 | 7,686 |

The present value of the three cash flows is $17,468 million.

The terminal value is 2028 consensus EBITDA of $15,739.18 million [12] times the peer median trailing multiple of 15.87446 [13]:

15.87446 × 15,739.18 = $249,851 million

Discounted 2.075 years, the present value is $216,856 million. Enterprise value is $17,468 million plus $216,856 million, or $234,323 million. Subtract net debt of $28,026 million. The shares are worth $206,297 million.

206,297 / 594.250416 = $347.16 per share

That is 15.0% above $301.96. It is outside the band. The same cash flows and the same 15.87446 exit multiple, discounted at one percentage point either side of 7.063%, stay outside the band as well.

| WACC | Price | Versus $301.96 | Band |
|---|---:|---:|---|
| 6.063% | $354.72 | +17.5% | Outside |
| 7.063% | $347.16 | +15.0% | Outside |
| 8.063% | $339.80 | +12.5% | Outside |

**In short.** A hurdle of 6.063% and a hurdle of 8.063% both leave the cash-flow price more than 10% above $301.96.

The valuation uses 7.063%. The other two rows are the same trailing EBITDA exit at a different rate. Section 3.5 keeps these cash flows and this rate. The cash-flow estimate is the forward EBITDA exit, $339.69.

## 3.3 Method 2 — Trading comparables

The comparables method prices the railroad at the multiple investors pay for a Class I railroad’s operating profit. Enterprise value divided by EBITDA is the multiple. It sits above interest and above depreciation, so differences in debt and in depreciation do not set the comparison. The method uses the last twelve months. The next fiscal year is a check. Price divided by earnings is a second check.

### 3.3.1 Peer multiples

The peers are the three publicly traded Class I railroads that are not part of this merger: CSX, Canadian National, and Canadian Pacific Kansas City [13]. Norfolk Southern’s price is the deal price, so its multiple is not in the median. Truckers and other companies on the trading-comps sheet are not in it either.

| | Last-twelve-months EV / EBITDA | Next-fiscal-year EV / EBITDA | Next-fiscal-year EV / revenue | Last-twelve-months P / E |
|---|---:|---:|---:|---:|
| CSX | 15.87 | 15.55 | 7.48 | 27.44 |
| Canadian National | 13.85 | 14.80 | 7.09 | 23.07 |
| Canadian Pacific Kansas City | 16.99 | 17.66 | 8.81 | 31.59 |
| Median | 15.87 | 15.55 | 7.48 | 27.44 |

**In short.** Three railroads, and the middle one sets the multiple. On earnings already reported, that middle value is 15.87 times profit.

The median is the middle company, CSX, on each of these columns. The mean is not used. One high multiple and one low multiple would both move a mean. Union Pacific’s own last-twelve-months multiple on the same sheet is 15.27.

The workbook multiple is used as printed. For the two Canadian companies, the dollar price divided by earnings per share does not equal the printed price-to-earnings multiple, and market value plus net debt does not reproduce the printed enterprise-value multiple. The sheet’s multiple is the comparable.

### 3.3.2 Implied price

Last-twelve-months EBITDA on the trading-comps sheet is $13,604 million [13].

15.87446 × 13,604 = $215,956 million

Subtract net debt of $28,026 million. The shares are worth $187,930 million.

187,930 / 594.250416 = $316.25 per share

That is 4.7% above $301.96. It is inside the band.

The same sheet’s next-fiscal-year median, 15.54991, applied to 2026 consensus EBITDA of $13,682.82 million [12], gives $310.88. That check is also inside the band. The method itself is the trailing median.

Price to earnings, using the same three peers, is a check and not the method. The trailing median is 27.4375. Last-twelve-months diluted earnings per share are $12.821 [15].

27.4375 × 12.821 = $351.78

That is 16.5% above $301.96, outside the band. The check is not adopted. The printed price-to-earnings ratios for the Canadian railroads do not rebuild from the converted earnings per share. Enterprise value to EBITDA is the metric for both methods. The revenue column is on the sheet and is not the exit.

## 3.4 Merger overlay

Neither price includes Norfolk Southern. A close would add Norfolk Southern’s own forecast, about 225 million new shares, and about $20 billion of cash funded by new debt and operating cash [2]. About 225 million new shares on the 594.3 million shares outstanding would take the count to about 819 million. That is about 38% more shares than are outstanding today, and that count is not used in either price. Management’s synergy figures are not in the consensus and are not in these prices. A delay leaves both prices as they stand. A block can require a termination fee of $2.5 billion [2]. On 594,250,416 shares that is $4.21 a share. No consensus mean in the files assumes the acquisition closes [12].

## 3.5 When the result is more than 10% from the market

| Method | Price | Versus $301.96 | Band |
|---|---:|---:|---|
| Comparables, trailing EV / EBITDA | $316.25 | +4.7% | Inside |
| Discounted cash flow, trailing EV / EBITDA | $347.16 | +15.0% | Outside |
| Discounted cash flow, forward EV / EBITDA | $339.69 | +12.5% | Outside |
| Price / earnings check | $351.78 | +16.5% | Outside, not adopted |
| Discounted cash flow, forward EV / revenue | $312.08 | +3.4% | Inside, not used |
| Equal-weight average of $316.25 and $339.69 | $327.97 | +8.6% | Inside |

**In short.** A price inside the band is within 10% of today’s $301.96. The peer method is inside, at $316.25. The cash-flow method is outside, at $339.69. Their average is $327.97. Section 5 keeps the hold on the peer price after testing whether that average survives a historical exit multiple.

The cash-flow price is outside, so the cash flows, the discount rate, and the exit multiple were checked against the files.

The cash flows stay on the corrected basis. The 2026 line is the fourth-quarter consensus only, because net debt is dated 30 September 2026. Operating income, tax, depreciation, and capital spending for 2027 and 2028 are the consensus means. There is no consensus line for working capital. The zero change is the assumption already stated in section 2. Cutting those cash flows further would be a change made to reach $301.96.

The discount rate stays. The 0.85 beta, the 3.95% risk-free rate, the 4.46% premium, and the 4.1% interest rate are the file inputs. One percentage point either side of 7.063%, in the table in section 3.2, leaves the price above $332.16. Replacing 0.85 with the valuation file’s adjusted beta of 0.50 lowers the cost of equity to 6.18% and the WACC to 5.73%. That raises the cash-flow price to about $350, farther from $301.96. The 0.50 beta is not a way to close the gap.

The exit multiple is the choice that the files can support a second way. The first terminal value puts a trailing multiple on 2028 EBITDA. The trailing multiple is what the market pays for earnings already reported. The year being capitalized is two years ahead. The multiple the same peers carry on next fiscal year’s EBITDA has a median of 15.54991 [13]. Applied to 2028 consensus EBITDA:

15.54991 × 15,739.18 = $244,743 million

Discounted on the same date and at the same 7.063%, and run through the same bridge, the price is $339.69. That is 12.5% above $301.96. It is still outside the band.

Union Pacific’s own trailing multiple, 15.27418, on the same 2028 EBITDA and the same discount rate, gives $333.36, still 10.4% above the market. A price of $301.96 would require an exit multiple of 13.91. Canadian National’s trailing multiple, 13.85, is just below that figure, and it is one peer, not the median.

The multiples file gives a sourced second reading of that exit [15]. Yearly average enterprise value to last-twelve-months EBITDA was 14.32, 13.14, 14.77, 13.29, and 14.63 for 2022 through the 2026 year-to-date print. The same file’s 2 December 2026 close multiple is 15.32. Putting the 2026 year-to-date average of 14.63 on 2028 EBITDA, with the same cash flows and the same 7.063% discount rate, gives about $318.53. An exit of 14.0 times gives about $304.05. Both sit inside the band. Both sit below the thirteen-month required price in section 5. The forward peer median of 15.55 times is the high case, not the average case in the file.

The cash flows and the discount rate do not bring the peer-median exit inside the band. A historical average exit does. Enterprise value to EBITDA at today’s peer median stays outside. Price to earnings stays outside. The trading-comps sheet also prints enterprise value divided by revenue [13]. The forward median of CSX, Canadian National, and Canadian Pacific Kansas City is CSX, at 7.47566 times. Consensus revenue in 2028 is $30,209.88 million [12].

7.47566 × 30,209.88 = $225,839 million

Discounted 2.075 years at the same 7.063%, the present value is $196,015 million. Added to the present value of the cash flows, $17,468 million, and after net debt of $28,026 million, the shares are worth $185,456 million.

185,456 / 594.250416 = $312.08 per share

That is 3.4% above $301.96. It is inside the band, and it is not the exit. Enterprise value to revenue prices the railroad on sales. The peers do not share one EBITDA margin. The cash-flow estimate stays the forward EBITDA exit, $339.69.

The two methods are then averaged with equal weight:

(316.25 + 339.69) / 2 = $327.97

That is 8.6% above $301.96. It is inside the band. Norfolk Southern is not in either input. The peer set is already CSX, Canadian National, and Canadian Pacific Kansas City.

## 3.6 Valuation summary

The chosen mix is a discounted cash flow and a trading-comparables value, both on enterprise value to EBITDA. The cash flow discounts unlevered free cash flow at 7.063% and exits at the forward peer median, 15.55 times 2028 EBITDA. The 2026 cash flow is the fourth-quarter consensus only. The comparables value uses the trailing peer median, 15.87 times last-twelve-months EBITDA of $13,604 million from the trading-comps sheet. The peers are CSX, Canadian National, and Canadian Pacific Kansas City.

| Step | Discounted cash flow | Comparables |
|---|---|---|
| Operating result | 2026 Q4 and 2027–2028 consensus operating income, tax, depreciation, and capital spending [12] | Last-twelve-months EBITDA of $13,604 million on the trading-comps sheet [13] |
| Multiple | Peer median 15.55 times 2028 EBITDA, discounted as the terminal value [13] | Peer median 15.87 times last-twelve-months EBITDA [13] |
| Discount rate | 7.063%, from beta 0.85 [8], the valuation-file rates [13], and the 4.1% debt rate [15] | None. The multiple is already a market price |
| Bridge | Enterprise value minus $28,026 million, divided by 594,250,416 shares [8] | The same bridge |
| Price | $339.69 | $316.25 |
| Equal-weight average | $327.97 | $327.97 |

![Union Pacific football field at 4 December 2026](3_UNP_Football_Field.png)

![Union Pacific value per share](3_UNP_Valuation.png)

The bars are the market price, the comparables price of $316.25, the equal-weight average of $327.97, and the cash-flow price of $339.69. Each bar names its multiple or its rate and its distance from $301.96. The cash-flow bar is above the shaded band. The scale begins at $200.

The shaded band is $271.76 to $332.16. The vertical line is the market price, $301.96. Each row names its metric, and the result at the right includes the distance from $301.96. The ends of the blue bar are Canadian National and Canadian Pacific Kansas City.

The grey bar is the high and low month-end price on the stock-chart file from 31 December 2025 through 4 December 2026 [8]. Each price is that row’s market value divided by that row’s shares. The low is $231.32, on 31 December 2025. The high is $304.00, on 30 October 2026. The file is monthly, so the bar is not a daily high and low. The chart in section 3.1 is the path between those prices.

The blue bar applies each Class I peer’s trailing enterprise-value multiple to last-twelve-months EBITDA of $13,604 million, subtracts net debt of $28,026 million, and divides by 594,250,416 shares [13] [8]. Canadian National’s 13.85 times gives $269.88. The median, CSX at 15.87 times, is the diamond at $316.25. Canadian Pacific Kansas City’s 16.99 times gives $341.81. Norfolk Southern is not on the bar.

The cash-flow result is the forward peer median of enterprise value to EBITDA, 15.55 times 2028 EBITDA, discounted at 7.063%. That price is $339.69, above the band. The equal-weight average of $316.25 and $339.69 is $327.97, inside the band. The revenue exit of $312.08 is calculated in section 3.5 and is not used. The merger is not a bar, because neither price includes Norfolk Southern.

The comparables price, $316.25, values the railroad on earnings already reported. The cash-flow price, $339.69, capitalizes 2028 EBITDA at the peers’ forward multiple and discounts that value for about two years. Their average, $327.97, is the equal-weight result inside the band. That average needs today’s forward multiple to hold. A historical average exit puts the cash-flow result near $304 to $319. The buy, the holding period, and the exit are section 5.

**In short.** The shaded band is the same 10% test. The peer price sits inside it. The cash-flow price is the mark above it.

## Sources

[2] Union Pacific Corporation, Form 10-Q for the quarter ended 30 September 2026. About 225 million shares, about $20 billion of cash, and the $2.5 billion termination fee.

[7] S&P Capital IQ, annual income statement. Reported 2025 revenue, EBITDA, operating income, and diluted earnings per share.

[8] S&P Capital IQ, Union Pacific stock chart, 4 December 2026. Price $301.96, 594,250,416 shares, market value $179,439,855,615, enterprise value $207,465,855,615, and beta 0.85.

[12] S&P Capital IQ Estimates, consensus means for 2026 through 2028, in `Consensus.csv`. Fourth-quarter 2026 operating income, depreciation, and capital spending are the 2026 cash-flow inputs.

[13] S&P Capital IQ, valuation workbook and `unp_valuation.pdf`. Peer multiples for enterprise value to EBITDA and enterprise value to revenue, target-company EBITDA of $13,604 million, the 3.95% risk-free rate, the 4.46% equity premium, and the 0.50 adjusted beta that this section does not use. The cash-flow estimate uses the forward EBITDA median. The comparables estimate uses the trailing EBITDA median. The revenue multiple is calculated and is not used.

[14] S&P Capital IQ, quarterly balance sheet at 30 September 2026. Total debt $31,112 million, cash and short-term investments $3,086 million, net debt $28,026 million.

[15] S&P Capital IQ, key statistics, capital structure, and multiples. Last-twelve-months Key Stats EBITDA $13,281 million, last-twelve-months diluted earnings per share $12.821, the 2025 weighted-average interest rate on long-term debt of 4.1%, and the yearly average enterprise-value-to-EBITDA multiples in `Multiples.csv`.

The full citation for each number is in `sources.md`.
