# Budget Calculations Explained

This document explains how the Adaptive Budgeting feature calculates all numeric values.

## Overview

The Adaptive Budgeting system analyzes your transaction history from Firestore to auto-generate monthly budgets, monitor spending velocity, and provide smart alerts. All calculations happen in the backend (`backend/services/budgetService.js`).

---

## 1. Expected Monthly Income (`totalIncomeExpected`)

**How it's calculated:**
- Fetches last 60-90 days of transactions from Firestore
- Filters for **income transactions** (type = 'credit' OR amount > 0)
- Calculates:
  ```
  Total Income = Sum of all income transactions in last 60-90 days
  Days Covered = Number of days with transactions
  Daily Average Income = Total Income / Days Covered
  Expected Monthly Income = Daily Average × 30 days
  ```

**Example:**
- Last 60 days: ₹60,000 total income
- Daily average: ₹1,000
- Expected monthly: ₹30,000

**Why:** Uses rolling average to handle variable gig worker income

---

## 2. Average Monthly Expenses

**How it's calculated:**
- Fetches last 60 days of transactions
- Filters for **expense transactions** (type = 'debit' OR amount < 0)
- Calculates:
  ```
  Total Expenses = Sum of all expense amounts (absolute values)
  Daily Average Expenses = Total Expenses / Days Covered
  Average Monthly Expenses = Daily Average × 30 days
  ```

**Fallback:** If no expenses found, defaults to ₹10,000/month

---

## 3. Buffer Target (`bufferTarget`)

**How it's calculated:**
- First calculates **Income Volatility** (coefficient of variation):
  ```
  Monthly Incomes = Group income by month (last 3 months)
  Mean = Average of monthly incomes
  Standard Deviation = Square root of variance
  Coefficient of Variation = Std Dev / Mean
  ```

- Then calculates buffer multiplier (k):
  ```
  k = 0.5 + (volatility × 1.5)
  k = Clamped between 0.5 and 1.5
  ```

- Finally:
  ```
  Buffer Target = Average Monthly Expenses × k
  ```

**Example:**
- Average expenses: ₹20,000/month
- Volatility: 0.3 (medium)
- k = 0.5 + (0.3 × 1.5) = 0.95
- Buffer target: ₹20,000 × 0.95 = ₹19,000

**Why:** Higher income volatility = higher buffer needed for safety

---

## 4. Buffer Current (`bufferCurrent`)

**How it's calculated:**
1. Checks user profile in Firestore for `bufferAmount` field
2. If not found, defaults to 0
3. (Future: Could calculate from positive balance trends)

**Note:** Currently simplified - assumes user hasn't set a buffer amount yet

---

## 5. Category Allocations (`monthlyLimit` per category)

**Base Allocation Percentages:**
- **Essentials:** 40%
- **Fuel & Work:** 25%
- **Subscriptions:** 10%
- **Discretionary:** 25%

**Mode Adjustments:**

### Survival Mode:
- Essentials: 50% (increased)
- Fuel & Work: 25% (same)
- Subscriptions: 5% (reduced)
- Discretionary: 20% (reduced from 25%)

### Growth Mode:
- Essentials: 35% (reduced)
- Fuel & Work: 20% (reduced)
- Subscriptions: 10% (same)
- Discretionary: 25% (same)
- **Plus:** Growth bucket = 30% of surplus (income - expenses)

**Calculation:**
```
Total Available = Expected Monthly Income
Buffer Reserve = min(10% of bufferTarget, 10% of income)
Spendable = Total Available - Buffer Reserve

Category Limit = Spendable × Allocation Percentage
```

**Example (Normal Mode):**
- Expected income: ₹30,000
- Buffer reserve: ₹3,000
- Spendable: ₹27,000
- Essentials: ₹27,000 × 40% = ₹10,800

---

## 6. Spent This Period (`spentThisPeriod`)

**How it's calculated:**
1. Fetches all transactions for the current month from Firestore
2. Maps each transaction to a budget category using `mapToBudgetCategory()`:
   - Checks transaction category field
   - Matches keywords (e.g., "food", "groceries" → Essentials)
   - Defaults to "discretionary" if no match
3. Filters transactions by category AND type = 'debit'
4. Sums absolute values:
   ```
   Spent = Sum of |amount| for all matching transactions
   ```

**Example:**
- Current month: 10 transactions totaling ₹8,500 in "Essentials"
- Spent this period: ₹8,500

---

## 7. Remaining Budget (`remaining`)

**Simple calculation:**
```
Remaining = Monthly Limit - Spent This Period
Remaining = max(0, Remaining)  // Never negative
```

**Example:**
- Monthly limit: ₹10,800
- Spent: ₹8,500
- Remaining: ₹2,300

---

## 8. Daily Recommended (`dailyRecommended`)

**How it's calculated:**
```
Days in Month = getDaysInMonth(year, month)  // e.g., 30 or 31
Daily Recommended = Monthly Limit / Days in Month
```

**Example:**
- Monthly limit: ₹10,800
- Days in month: 30
- Daily recommended: ₹360/day

**Why:** Helps users pace their spending evenly through the month

---

## 9. Burn Rate (`burnRate`)

**How it's calculated:**
```
Current Day of Month = getCurrentDayOfMonth()  // e.g., 15
Burn Rate = Spent This Period / Current Day
```

**Example:**
- Spent: ₹8,500
- Current day: 15
- Burn rate: ₹8,500 / 15 = ₹566.67/day

**Why:** Shows if you're spending faster or slower than recommended

---

## 10. Days Until Exhausted (`daysUntilExhausted`)

**How it's calculated:**
```
if (burnRate > 0) {
  Days Until Exhausted = Remaining / Burn Rate
} else {
  Days Until Exhausted = Infinity
}
```

**Example:**
- Remaining: ₹2,300
- Burn rate: ₹566.67/day
- Days until exhausted: ₹2,300 / ₹566.67 = 4.1 days ≈ 4 days

**Why:** Alerts user when they'll run out of budget before month end

---

## 11. Total Planned (`totalPlanned`)

**How it's calculated:**
```
Total Planned = Sum of all category monthly limits
if (mode === 'growth') {
  Total Planned += Growth bucket amount
}
```

**Example:**
- Essentials: ₹10,800
- Fuel & Work: ₹6,750
- Subscriptions: ₹2,700
- Discretionary: ₹6,750
- Total: ₹27,000

---

## 12. Confidence Score (`confidenceScore`)

**How it's calculated:**
1. **Factor 1: Income Volatility**
   ```
   Volatility Factor = max(0.3, min(1.0, 1 - volatility))
   ```
   - Low volatility = higher confidence
   - High volatility = lower confidence

2. **Factor 2: Data Coverage**
   ```
   Coverage Factor = max(0.2, min(1.0, transactions.length / 30))
   ```
   - More transactions = higher confidence
   - Fewer transactions = lower confidence

3. **Factor 3: Buffer Health**
   ```
   Buffer Ratio = bufferCurrent / bufferTarget
   Buffer Factor = max(0.2, min(1.0, bufferRatio))
   ```
   - Healthy buffer = higher confidence
   - Low buffer = lower confidence

4. **Final Score:**
   ```
   Confidence Score = Volatility Factor × Coverage Factor × Buffer Factor
   Confidence Score = Clamped between 0 and 1
   ```

**Example:**
- Volatility: 0.3 → Factor: 0.7
- Coverage: 45 transactions → Factor: 1.0
- Buffer: 60% of target → Factor: 0.6
- Score: 0.7 × 1.0 × 0.6 = 0.42 = 42%

**Labels:**
- 75-100%: High Confidence
- 50-75%: Medium Confidence
- 25-50%: Low Confidence
- 0-25%: Very Low / Danger Zone

---

## 13. Daily Spend Data (for Velocity Chart)

**How it's calculated:**
1. Groups current month transactions by day
2. For each day (1-31):
   ```
   Actual Daily = Sum of expenses for that day
   Actual Cumulative = Sum of all expenses from day 1 to current day
   Ideal Cumulative = Daily Recommended × Day Number
   ```

**Example (Day 10):**
- Daily recommended: ₹360
- Ideal cumulative: ₹360 × 10 = ₹3,600
- Actual cumulative: ₹4,200 (from transactions)

---

## 14. Buffer History (for Buffer Chart)

**How it's calculated:**
1. Generates 30 data points (one per day)
2. For each day:
   ```
   Days Ago = 30 - index
   Buffer Amount = Start Buffer + (Growth Rate × Days Ago)
   Start Buffer = 50% of bufferTarget
   Growth Rate = (bufferCurrent - startBuffer) / 30
   ```

**Note:** Currently simplified - shows linear growth trend. In production, would use actual historical buffer data.

---

## Transaction Category Mapping

**How transactions are mapped to budget categories:**
- **Essentials:** food, groceries, rent, utilities, electricity, water, gas
- **Fuel & Work:** fuel, petrol, diesel, uber, rapido, zomato, swiggy
- **Subscriptions:** subscription, netflix, spotify, prime, disney
- **Discretionary:** shopping, entertainment, leisure, dining, restaurant, cafe
- **Default:** Anything else → Discretionary

---

## Summary

All values are calculated from:
1. **Transaction history** (last 30-90 days from Firestore)
2. **User profile** (buffer amount, risk tolerance - if available)
3. **Current month transactions** (for "spent this period")
4. **Time-based calculations** (days in month, current day, etc.)

The system is **fully automatic** - no user input required. Budgets adjust based on your actual spending patterns!

