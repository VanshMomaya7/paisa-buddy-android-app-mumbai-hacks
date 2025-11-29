# Fincognia – Agentic Financial Coach

Implementation reference for Cursor.  
Design tokens, colors, and components come from `designClaude.json`.  
This file defines product context, features, flows, and constraints for implementation.


## 1. Problem and Vision

**Problem**

Most people with irregular or multi-source income (gig workers, freelancers, informal jobs) cannot rely on generic “save more, spend less” advice.  
They have:
- Volatile income (gig payouts, cash, UPI)
- Non-uniform expenses (festivals, bills, emergencies)
- Low bandwidth to manually budget

Static trackers only show charts. They do not:
- Forecast shortfalls early enough
- Protect necessary bills
- Adapt plans when reality changes

**Vision**

An **agentic financial coach** that:
- Continuously ingests real transaction data (SMS, email, manual input)
- Forecasts cashflow (7/30/90 days)
- Detects risk (shortfall, overspending, subscription leaks)
- Dynamically adjusts monthly plans and goals
- Delivers clear, concrete recommendations and alerts in natural language (chat and notifications)


## 2. Target Users

Primary:
- Gig workers (delivery, ride-hailing, freelance platforms)
- Informal/irregular-income earners
- Early-career users managing small but volatile cashflows

Secondary:
- Anyone wanting a proactive personal finance autopilot

UX constraints:
- Must work well on Android, mobile-first
- Should handle low financial literacy (voice, simple language)
- Minimal manual data entry whenever possible


## 3. High-Level Architecture

**Client**
- React Native (TypeScript), Android-first
- State management: any predictable store (Zustand/Redux) is acceptable
- Navigation: bottom tab + stack navigators

**Backend**
- Node/Express or NestJS
- Firebase/Auth + Firestore as main database
- FCM for push notifications

**Data sources**
- SMS ingestion for bank/UPI messages (Android native module)
- Optional email/statement parsing (lightweight, Phase 2)
- Manual inputs for cash, goals, planner forms

**AI/Agent**
- Backend “agent” layer:
  - Tools/services: transactions, forecasts, subscriptions, goals, scores
  - LLM wrapper that calls tools and generates natural language responses for the Coach
  - Scheduler/trigger system for periodic forecasts and risk detection

Cursor can assume LLM and tool orchestration exists behind REST endpoints. Implementation in this repo should focus on:
- API contracts
- React Native UI
- Data models
- Local state and flows


## 4. Core Modules and Features

Treat modules as conceptual groupings. Cursor can organize code into folders aligned with these.

### 4.1 Data Engine (MVP)

Purpose: ingest, normalize, and summarize financial data.

Features:
- **User Profile & Income Type**
  - Capture: income type (gig/freelance/salaried/mixed), fixed obligations, dependents, risk tolerance, priorities.
  - Used as input for planner, Money Weather, and risk scores.

- **Transaction Ingestion via SMS (Android)**
  - Native module: READ_SMS permission; whitelist bank/UPI senders.
  - RN sends selected SMS to backend for parsing.
  - User must opt-in explicitly.

- **Optional Email / Statement Ingestion (Phase 2)**
  - Manual upload / connector to parse statements.
  - Can be stubbed or mocked initially.

- **Transaction Normalization & Categorization**
  - Backend converts raw messages into structured transactions:
    - timestamp, amount, credit/debit, merchant, channel, inferred category, recurring flag.
  - Categorization can be rule-based initially.

- **Transaction History Screen**
  - Grouped by date.
  - Category icons and amounts.
  - User can correct category; corrections sent back to backend.

- **Total Balance & Savings**
  - Dashboard card summarizing:
    - Simulated “current balance”
    - Savings / emergency buffer totals
  - Source: transactions + buffer documents.

- **Budget Analysis**
  - Monthly breakdown of:
    - total income vs expenses
    - category-wise spend
    - recurring vs discretionary
    - variance vs previous month



### 4.2 Money Weather Autopilot (Core Agent, MVP)

Purpose: forecast cashflow, detect risk, adjust plans, and act with user consent.

Features:
- **Cashflow Forecasting (7/30/90 days)**
  - Backend service returns predicted balance curve over 7/30/90 days.
  - Inputs: historical income/expense, fixed obligations, seasonal factors.

- **Cash Burn Simulator**
  - User-facing simulator:
    - “If I keep spending like the last N days, when do I hit zero?”
    - Sliders to adjust daily spend and see new zero-date.

- **Event Anticipation Engine**
  - Detects upcoming spikes:
    - recurring big bills (rent, EMI)
    - festivals / seasonal events
    - school fees or similar periodic costs
  - Adjusts recommended spending ceilings and buffer for the month.

- **Subscription Manager**
  - Detects recurring payments (by merchant + cadence).
  - Lists subscriptions with:
    - monthly cost
    - last payment date
    - pause/cancel recommendations.

- **Emergency Fund / Buffer Logic**
  - Computes recommended emergency buffer:
    - function of income volatility, fixed expenses, risk preference.
  - Tracks progress towards buffer target.

- **Split-Second Spending Verdict**
  - Quick tool: user enters “Can I spend X on Y?”
  - Agent answers:
    - yes / no / defer
    - with a short explanation referencing goals, upcoming bills, and forecast.

- **Dynamic Monthly Plan Adjustment**
  - When new income or unexpected spend hits:
    - Agent recomputes budget envelopes and goal contributions.
    - Changes are surfaced as:
      - updated plan values
      - “change log” messages in Coach and Money Weather screen.

This is the flagship module for the hackathon. It should be demoable end-to-end (even with simulated data).


### 4.3 Financial Planner & Goals (MVP)

Purpose: convert user inputs + data into living plans and goals.

Features:
- **Planner Conditional Setup Form**
  - At onboarding or in Planner screen:
    - ask about typical monthly income range, must-pay bills, savings preference.
  - Output:
    - starter monthly budget plan.

- **Goals Management**
  - Users create named goals:
    - emergency fund, education, big purchase, etc.
  - Each goal:
    - target amount
    - target date
    - recommended monthly contribution
  - Plan + Money Weather adjustments affect contributions.

- **Financial Monitor / “Lawyer” Alerts**
  - Monitor:
    - overspending relative to plan
    - missed recurring obligations
    - low buffer before key dates
  - Emit structured alerts with severity and recommended actions.
  - Surfaces via:
    - notifications
    - Coach feed
    - highlight banners on key screens


### 4.4 Coach & Learning (MVP)

Purpose: deliver insights, explanations, and education.

Features:
- **Chat-based Financial Coach**
  - Conversational interface.
  - User can ask questions like:
    - “How am I doing this month?”
    - “Why are you saying I shouldn’t buy this phone?”
  - Backend agent calls tools (forecasts, budgets, goals) and returns natural language responses.

- **Voice-Assisted Interface (Optional v1)**
  - Mic button in Coach/Home.
  - Speech-to-text → same Coach pipeline.
  - Implementation can be minimal; focus is intent, not perfect speech UX.

- **Gamified Learning Quizzes**
  - Financial literacy quiz sets:
    - budgeting basics
    - good vs bad debt
    - savings habits
  - Track streaks, correctness, simple scores.

- **Fraud Quiz Module**
  - Scenario-based questions on:
    - UPI scams
    - phishing
    - OTP misuse
  - Goal: improve fraud awareness.

- **Journal Prompts**
  - Periodic prompts:
    - “Describe one purchase you regret this week”
    - “What made you overspend this weekend?”
  - Stored as journal entries linked to time periods or categories.

- **Credit Card Simulator (Static Learning Page)**
  - Visual, interactive simulator showing:
    - interest accumulation
    - payoff time vs monthly payment
  - Purely educational, no real credit integration.
  - Functions as a standalone learning screen.


### 4.5 Risk & Financial Health (MVP)

Purpose: quantify resilience and risk to guide interventions.

Features:
- **Income Volatility Score**
  - Metric derived from:
    - variance in monthly income
    - frequency and irregularity of payouts
  - Used to:
    - drive recommended buffer size
    - highlight gig instability.

- **Behavioral Financial Health Score**
  - Composite score built from:
    - on-time bill-like payments
    - overspending vs plan
    - subscription leakage
    - buffer days until zero
  - Displayed as:
    - score with breakdown and simple text interpretation.

- **Basic Monthly Tax Estimate for Freelancers**
  - Rough monthly tax buffer suggestion:
    - based on categorized income and simplified slabs.
  - No real tax filings, purely guidance:
    - “Set aside ₹X/month for tax”.


### 4.6 Markets & Gig Playground (Secondary / Phase 2)

Purpose: explore markets and gig analytics without real financial risk.

Features:
- **Stock Market Simulator (Paper Trading)**
  - Dummy/simulated market data.
  - User can place virtual trades, track P&L.
  - Education-only; no real money.

- **FinBERT News Sentiment Card**
  - Daily market sentiment card:
    - Positive / Neutral / Negative with a simple score.
  - Based on RSS/news processed by FinBERT (backend).
  - Small, non-intrusive element, not the app’s core.

- **Zomato MCP – Gig Earnings Pattern View (planned last)**
  - Analyze sample gig-platform data (e.g., Zomato-like):
    - earnings by hour/day
    - volatility patterns
  - Show:
    - best times to work
    - stability vs risk

- **Offer Inceptor (Optional)**
  - Parse SMS/email notifications for offers/cashbacks.
  - Surface only:
    - high-relevance offers tied to actual spending categories.


### 4.7 Infrastructure & Cross-Cutting

Features:
- **Authentication**
  - Phone OTP or email/password.
  - Map to user documents in Firestore.

- **Firestore Storage**
  - Collections for:
    - users
    - transactions
    - goals
    - forecasts
    - alerts
    - health scores
    - quiz results
    - journals

- **Notifications**
  - FCM push + in-app notifications:
    - plan changes
    - risk alerts
    - coach nudges.

- **Design System Integration**
  - Use `designClaude.json` as the single source of truth for:
    - colors
    - typography
    - spacing
    - component styles
  - React Native components should map to these tokens consistently.


## 5. Navigation and Screen Map

Cursor can adjust details, but maintain this approximate structure.

**Bottom Tab Navigation (example):**
1. **Home**
   - Total balance & savings
   - Key Money Weather summary
   - Top alerts
   - Quick link to Split-Second Verdict

2. **Coach**
   - Chat UI
   - Voice input button
   - Access to journal prompts

3. **Transactions**
   - Transaction history
   - Filters, search
   - Category editing

4. **Money Weather**
   - Forecast charts (7/30/90 days)
   - Cash Burn Simulator
   - Event list
   - Subscription manager
   - Emergency buffer summary

5. **Learn / Health**
   - Gamified quizzes
   - Fraud module
   - Credit simulator
   - Financial health score
   - Basic tax estimate

Secondary screens (stack navigators):
- Onboarding / Planner setup
- Goals management
- Settings (profile, permissions, data sources)
- Playground (stock simulator, FinBERT card, Zomato MCP) if included in MVP or Phase 2


## 6. Key Flows

Cursor should design API contracts and UI interactions to support at least these flows.

1. **New user onboarding**
   - Auth → profile form → planner setup → SMS permission → initial sync → first Money Weather forecast.

2. **Continuous ingestion and forecasting**
   - Background or periodic SMS read → backend ingestion → updated transactions and forecasts → alerts/plan changes → notifications and Coach messages.

3. **Shortfall prevention**
   - Forecast detects upcoming negative buffer → adjust plan → highlight specific cuts or subscription pauses → user approves actions via UI.

4. **Split-second verdict**
   - User opens quick verdict, inputs a spend → app queries backend tool → returns yes/no with reasoning aligned to user’s goals and obligations.

5. **Learning engagement**
   - User completes quizzes, credit simulator, and journal prompts → health score and coach nudges adapt accordingly.


## 7. Scope for Hackathon vs Future

Hackathon MVP should fully implement:
- Data Engine (SMS ingestion, history, balance, basic budget analysis)
- Money Weather basics (forecast, burn simulator, emergency buffer, simple subscriptions)
- Planner & Goals (basic)
- Coach (chat UI; can simulate backend responses)
- Risk & Health (at least volatility + one simple health metric)
- Basic quizzes and credit simulator as simple, static or semi-static modules

Phase 2 / optional:
- Email ingestion
- Full subscription detection sophistication
- Stock simulator
- FinBERT sentiment
- Zomato MCP
- Offer Inceptor
- Voice assistant

Cursor should treat Phase 2 modules as stubs or separate folders that can be fleshed out later without blocking MVP.


## 8. Implementation Notes for Cursor

- Respect naming and styling from `designClaude.json` for UI.
- For features, use this file as the semantic guide:
  - You may reorganize code structure, screens, or component boundaries if the functional intent remains.
- When in doubt:
  - Prioritize reliability of core flows (ingestion → forecast → alerts → coach) over breadth of features.
- You can mock backend responses where necessary but keep the data models consistent with these modules.
