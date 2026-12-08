# Cipla vs Dr. Reddy’s Laboratories: Valuation Comparison

## Overview

An Excel model that estimates the intrinsic value per share of two Indian pharmaceutical companies, Cipla and Dr. Reddy’s Laboratories, and compares it with the market price. It combines a discounted cash flow (DCF) model with relative valuation, using FY17–FY26 annual data and quarterly data up to September 2026.

## Methodology

- **Financial analysis:** growth, margins, ROE (with DuPont breakdown), ROCE, leverage, working capital and cash flow quality.
- **FCFF DCF:** five-year forecast (FY27E–FY31E). Revenue growth starts at the 5-year historical CAGR and fades towards 5% terminal growth. Cash flows are discounted at a CAPM-based WACC, with a Gordon growth terminal value.
- **Sensitivity analysis:** intrinsic value across a range of WACC (±2%) and terminal growth (±1%).
- **Relative valuation:** each company’s own 5-year average P/E, EV/EBITDA and P/B, with a peer multiple cross-check.
- **Blended value:** 50% DCF and 50% relative valuation. A stock is labelled undervalued if this value is more than 15% above the market price, and overvalued if more than 15% below it.

## Key results

| Value per share (₹) | Cipla | Dr. Reddy’s |
|:---|---:|---:|
| Current market price used | 1,470 | 1,384 |
| DCF (base case) | 836 | 907 |
| DCF range (sensitivity) | 633–1,333 | 634–1,613 |
| Relative valuation | 1,192 | 1,010 |
| Blended value | 1,014 | 959 |
| Blended upside / (downside) | (31.0%) | (30.7%) |
| Verdict | Overvalued | Overvalued |

The peer cross-check, which is not part of the blended value, gives about ₹1,430 (Cipla) and ₹1,428 (Dr. Reddy’s), close to or above market prices. The verdict therefore depends on the method used.

## Workbook structure

| Sheet | Contents |
|:---------|:------------------|
| Summary | Valuation results, verdict and financial comparison |
| Assumptions | Editable inputs for both companies |
| Cipla_Data, DRL_Data | Historical financials and derived ratios |
| Cipla_DCF, DRL_DCF | WACC, forecasts, DCF and sensitivity grid |
| Relative | Multiple-based valuation and peer cross-check |

## How to use

1. Download `Cipla_vs_DrReddys_Valuation.xlsx` and open it in Microsoft Excel.
2. Change the inputs (blue) in the **Assumptions** sheet.
3. Review the updated results in the **Summary** sheet.

## Data source

Company financials are from Screener.in exports.

## Limitations

- Beta (0.7), risk-free rate (7.27%), equity risk premium (7%) and cost of debt (8%) are placeholder assumptions.
- Capital expenditure is estimated from balance sheet changes and may include acquisitions.
- Terminal value makes up about 74% (Cipla) and 79% (Dr. Reddy’s) of enterprise value.
- Trailing twelve-month earnings are well below FY26 levels, which affects the multiple-based values.
- The 50:50 weighting and 15% verdict band are judgement calls.

## Disclaimer

This project is for educational purposes only and is not investment advice.
