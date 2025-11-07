# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an NPM package that generates financial payment schedules (amortization tables). The package exports a single function `scheduleMaker` that creates installment payment schedules based on loan parameters.

## Development Commands

```bash
# Install dependencies
npm install

# Format code
npx prettier --write .

# Test manually (no automated tests currently)
node -e "const {scheduleMaker} = require('./index.js'); console.log(scheduleMaker({amount: 10000, periods: 12, startDate: '2024-01-01'}))"
```

## Architecture

This is a single-module package with all logic in `index.js`. The core function is `scheduleMaker`.

### scheduleMaker Algorithm

The function generates a payment schedule using a modified annuity calculation with several features:

**Key Parameters:**
- `amount`: Total amount to be paid
- `periods`: Number of payment periods
- `startDate`: Contract start date
- `unifiedDate`: Optional day of month to unify all payments (e.g., always on the 15th)
- `payFirst`: If true, first payment starts immediately; if false, starts one period later
- `rounded`: Round payments to nearest multiple (default: 5)
- `initialPayment`: Optional down payment amount
- `multipliers`: Array of `[multiplier, minDays, maxDays]` to adjust payments based on days past

**Payment Calculation Logic:**

1. **Date Handling**: If `unifiedDate` is specified, all payments are scheduled on that day of the month. The function handles month-end edge cases (e.g., if unified date is 31 but month has 30 days).

2. **Annuity with Maximum Tracking**: The algorithm ensures payments never decrease from period to period (`prevMaxPay` tracking). This prevents scenarios where early payments are larger than later ones.

3. **Multipliers Feature**: Allows adjusting payment amounts based on how many days have passed since `startDate`. For example, `[0.5, 0, 30]` would halve payments in the first 30 days. The multiplier affects the actual payment (`pay`) but tracks the difference in `payMaxDiff` to ensure total amount is still met.

4. **Debt Tracking**: Each period tracks remaining debt, accounting for both actual payments and deferred amounts from multipliers.

5. **Rounding**: All payment amounts are rounded up to the nearest `rounded` value (default: 5 units).

**Output Format:**
Returns an array of payment objects with:
- `id`: Payment number
- `pay`: Payment amount for this period
- `payMaxDiff`: Deferred amount from multiplier adjustment
- `debt`: Remaining debt after this payment
- `date`: Payment due date
- `doNotCount`: (initial payment only) Flag to exclude from certain calculations

## Important Implementation Notes

- The package uses CommonJS module syntax (`module.exports`)
- All date calculations use JavaScript Date objects
- The algorithm ensures the final payment covers any remaining balance due to rounding
- Days calculations use 86400000 milliseconds (24 hours)
- When `payFirst` is true, the first payment date equals the contract date; otherwise, it's one period later
