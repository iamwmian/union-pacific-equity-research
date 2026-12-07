# Sources

Every section of this report cites this list. A number in the text, such as [1], means the row below. A figure is cited only when the document is in this project. News articles, earnings-call transcripts, and filings that are not in the folder are not given a number.

Licensed Capital IQ files stay in `UNP/` and `NSC/` and are not part of the public repository. This page names them. It does not contain the files.

## Sources

[1] Union Pacific Corporation, Form 10-K for the year ended 31 December 2025, filed 6 February 2026. Business description, freight revenue by commodity, carloads, revenue per car, operating expenses, operating statistics, route miles, locomotives, fuel price, fuel surcharge, capital-program language, officers, and the median employee figure of $107,889. Local file: `UNP/unp_10k_fy2025.pdf`.

[2] Union Pacific Corporation, Form 10-Q for the quarter ended 30 September 2026, filed 22 October 2026. Merger consideration: about 225 million shares and about $20 billion of cash, and the $2.5 billion termination fee. Note 18 records that the first joint Surface Transportation Board application was not accepted as complete on 16 January 2026, that a revised application was filed on 30 April 2026 and accepted as complete effective 28 May 2026, that a procedural schedule was adopted on 18 August 2026, and that motions to dismiss were denied on 18 September 2026. Local file: `UNP/unp_10q_2026q3.pdf`.

[3] Union Pacific Corporation, earnings release, 22 October 2026. Third-quarter operating ratio, carloads, diluted earnings per share, the $3.5 billion capital plan, fuel expense of $1,040 million at $4.21 a gallon, nine-month fuel of $2,621 million, the 140 basis-point fuel effect on the operating ratio, freight revenue excluding the fuel surcharge, and adjusted debt / adjusted EBITDA of 2.4 times. Local file: `UNP/unp_earnings_release_2026q3.pdf`.

[4] S&P Capital IQ, *Union Pacific Corporation* company report. Long business description, products and services, competitors, customers, suppliers, people summary, compensation, and the document list that includes the investor presentation titled “America’s First Transcontinental Railroad,” dated 30 April 2026. Local file: `UNP/unp_capitaliq_report.pdf`.

[5] S&P Capital IQ, Union Pacific Corporation company profile. Holder percentages, institutional ownership, and float. Local file: `UNP/unp_company_profile.pdf`.

[6] S&P Capital IQ, Union Pacific Corporation public information book, 3 December 2026. Company summary, including the $301.96 price and the A− rating, and executive biographies. Local file: `UNP/unp_public_information_book.pdf`.

[7] S&P Capital IQ, Union Pacific annual financials. Income statement and cash flow for fiscal years 2021 through 2025, including diluted earnings per share, dividends, cash capital expenditure, and share repurchases. Local files: `UNP/Union Pacific Corporation_UNP(NYSE)_Annual/Income Statement.csv` and `Cash Flow.csv`.

[8] S&P Capital IQ, Union Pacific stock chart, monthly through 4 December 2026. Closing price $301.96, 594,250,416 shares, and a dividend yield of 1.88%. The dollar price on each row is that row’s market value divided by that row’s shares. Local file: `UNP/Union Pacific Corporation_UNP(NYSE)_Stock Chart/Union Pacific Corporation_UNP(NYSE)_Stock Chart.csv`.

[9] S&P Capital IQ, deal profile, Union Pacific Corporation to acquire Norfolk Southern Corporation, downloaded 2 December 2026. Agreement date, consideration of one share plus $88.82, cash consideration of $20,142 million, shareholder approval, the deal-profile note on the first Surface Transportation Board filing, the revised filing, and the expected close in the third or fourth quarter of 2027. The chronology used in the report is the Form 10-Q in [2], not the deal profile’s “rejected” wording. Local file: `NSC/Union Pacific Corporation to acquire Norfolk Southern Corporation_Deal Profile/unp_nsc_deal_profile.pdf`, with the cash consideration in `Deal Profile.csv` in the same folder. That file’s announcement marks are a deal value of $318.06 a share and an enterprise value of 13.68 times EBITDA. Its current marks are $391.49 a share and 16.69 times EBITDA.

[10] Union Pacific Corporation, Form 10-K leadership page, board of directors and senior management. Local file: `UNP/unp_leadership.png`.

[11] S&P Capital IQ, table extract from the Form 10-K in [1]. Commodity revenue, carloads, operating expenses, operating statistics, track, locomotives, officers, and the debt-maturity table. The extract is machine-read. Figures used in the report were checked against [1]. Local folder: `UNP/Union Pacific Corporation_UNP(NYSE)_10-K Tables/`.

[12] S&P Capital IQ Estimates, Union Pacific consensus means for fiscal 2026, 2027, and 2028, downloaded 4 December 2026. Local file: `UNP/Union Pacific Corporation_UNP(NYSE)_Annual/Consensus.csv`. This is the source for forecast revenue, EBITDA, operating income, depreciation, interest expense, normalized pretax income, the tax rate, normalized net income, normalized earnings per share, average diluted shares, the dividend, capital spending, and net debt. The file has no line for the change in net working capital. Operating income in this file is $11,020.69 million, $12,033.63 million, and $12,935.01 million. Normalized pretax income is $10,178.81 million, $11,146.54 million, and $12,046.08 million. Fourth-quarter 2026 operating income, depreciation, and capital spending are the 2026 inputs in the section 3 cash-flow model, because net debt is measured at 30 September 2026. The same file prints a high and a low beside each mean. Section 4 uses the 2028 EBITDA low of $15,093 million and the high of $16,409 million. That mean rests on 13 of 14 estimates.

## Added after section 1

These documents are in the project. Section 1 does not cite every one of them. Later sections use the next numbers and do not renumber the list above.

[13] S&P Capital IQ, Union Pacific valuation: trading comps, precedent transactions, and discounted cash flow. Local file: `UNP/unp_valuation.pdf`, with the workbook in `UNP/Union Pacific Corporation_UNP(NYSE)_Valuation/`. The trading-comps sheet is the source for the peer multiples, including enterprise value to EBITDA and enterprise value to revenue, and for Union Pacific’s target-company EBITDA of $13,604 million, which includes equity income. It prints Norfolk Southern at $338.20. That price is not in the peer median. Page 7 of the PDF is the source for the 3.95% risk-free rate, the 4.46% equity risk premium, the adjusted beta of 0.50, and the 5.71% WACC built from that beta. Section 3 uses the risk-free rate and the premium. It does not use the 0.50 beta or the 5.71% WACC. The cash-flow estimate uses the forward enterprise-value-to-EBITDA median. The comparables estimate uses the trailing enterprise-value-to-EBITDA median applied to the $13,604 million figure. The revenue multiple is calculated and is not the exit.

[14] S&P Capital IQ, Union Pacific quarterly financials, first quarter 2023 through third quarter 2026. Local folder: `UNP/Union Pacific Corporation_UNP(NYSE)_Quarterly/`.

[15] S&P Capital IQ, Union Pacific annual balance sheet, key statistics, and capital structure. Local folder: `UNP/Union Pacific Corporation_UNP(NYSE)_Annual/`. The income statement and cash flow in that folder are [7]. The consensus means are [12]. `Key Stats.csv` prints last-twelve-months EBITDA of $13,281 million, used in the credit ratios. The comparables method uses the $13,604 million figure in [13]. `Key Stats.csv` also prints 2026 and 2027 operating income of $11,026.78 million and $12,040.29 million. Those two cells are an earlier print. The forecast uses [12]. `Multiples.csv` in the same folder prints yearly average and year-end enterprise-value-to-EBITDA multiples; section 3 uses the yearly averages for 2022 through the 2026 year-to-date print.

[16] S&P Capital IQ, Norfolk Southern annual financials and consensus means for fiscal 2026, 2027, and 2028. Section 4 uses the consensus EBITDA, net debt, interest, and capital spending. Local folder: `NSC/Norfolk Southern Corporation_NSC(NYSE)_Annual/`. The consensus file is `Consensus.csv`.

[17] S&P Capital IQ, Norfolk Southern quarterly financials. Section 4 uses quarterly EBITDA from the fourth quarter of 2025 through the third quarter of 2026, net debt of $15,549 million and total debt of $17,147 million at 30 September 2026, and the current portion of long-term debt and leases at 31 December 2025. Local folder: `NSC/Norfolk Southern Corporation_NSC(NYSE)_Quarterly/`.

[18] S&P Capital IQ Estimates, Union Pacific revisions. Local file: `UNP/Union Pacific Corporation_UNP(NYSE)_Annual/Revisions.csv`. The file counts how many analysts revised an estimate up or down. It does not contain the dollar estimate. Section 4 uses the 2026 EBITDA count and the 2026 normalized earnings-per-share count for the last month and the last two months.

## Not a source

A Capital IQ chat produced a longer index that names other Form 10-Q and Form 8-K filings, earnings-call transcripts, conference presentations, and news articles. Those documents are not in this folder, so they are not cited. Estimates that were read from that chat and then checked against a file in this list are cited to the file, not to the chat.
