# Fincognia - Project Setup

## Overview

Fincognia is an agentic financial coach app built with React Native (TypeScript) for Android-first deployment. The app helps gig workers and people with irregular income manage their finances through forecasting, risk detection, and dynamic plan adjustments.

## Project Structure

```
FincogniaApp/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ui/              # Base UI components (Button, Card, Input)
│   │   └── charts/          # Chart components
│   ├── constants/           # Design tokens and constants
│   ├── modules/             # Feature modules
│   │   ├── dataEngine/      # Transaction ingestion & normalization
│   │   ├── moneyWeather/    # Cashflow forecasting & autopilot
│   │   ├── planner/         # Financial planning & goals
│   │   ├── coach/           # AI coach chat interface
│   │   ├── riskHealth/      # Health scores & risk metrics
│   │   └── playground/      # Phase 2 features
│   ├── navigation/          # Navigation setup
│   ├── native/              # Native module bridges
│   ├── screens/             # Screen components
│   ├── services/            # API services
│   ├── store/               # State management (Zustand)
│   ├── types/               # TypeScript type definitions
│   └── utils/               # Utility functions
├── android/                  # Android native code
└── ios/                      # iOS native code (optional)
```

## Design System

All design tokens are defined in `src/constants/designTokens.ts`, converted from `designClaude.json`.

### Key Design Principles
- **Clarity**: Strong visual hierarchy
- **Minimalism**: Clean interfaces with generous whitespace
- **Trust**: Professional appearance
- **Vibrancy**: Strategic use of bright accent colors
- **Accessibility**: High contrast, readable typography

### Colors
- Primary: `#0066FF` (Bright Blue)
- Accents: Cyan, Bright Green, Purple, Pink
- Neutrals: White, Light Gray, Medium Gray, Dark Gray, Black

## Navigation

- **Bottom Tabs**: Home, Coach, Transactions, Money Weather, Learn
- **Stack Navigator**: Onboarding, Settings, Goals, etc.

## Dependencies

### Core
- React Native 0.82.1
- React Navigation (Bottom Tabs + Stack)
- Zustand (State Management)
- React Native Gesture Handler
- React Native Safe Area Context

### UI
- React Native SVG
- React Native Linear Gradient
- React Native Chart Kit

### Native Modules (To be implemented)
- SMS Module for transaction ingestion
- Firebase (Auth, Firestore, Messaging)

## Setup Instructions

### Prerequisites
- Node.js >= 20
- Android Studio
- Java Development Kit (JDK)

### Installation

1. **Install dependencies:**
   ```bash
   cd FincogniaApp
   npm install
   ```

2. **For Android:**
   ```bash
   # Start Metro bundler
   npm start
   
   # Run on Android (in another terminal)
   npm run android
   ```

### Android Configuration

SMS permissions have been added to `AndroidManifest.xml`:
- `READ_SMS`
- `RECEIVE_SMS`
- `POST_NOTIFICATIONS` (Android 13+)

**Note**: The SMS native module (`src/native/SmsModule.ts`) is a placeholder. Actual implementation required in:
- `android/app/src/main/java/com/fincogniaapp/SmsModule.kt`

## Development Status

### ✅ Completed
- Project initialization
- Folder structure
- Design tokens
- Navigation setup
- Base UI components (Button, Card, Input)
- Screen placeholders for all 5 main tabs
- Android permissions setup
- Type definitions

### 🚧 Next Steps (MVP)
1. Implement SMS native module
2. Set up Firebase integration
3. Build Data Engine module
4. Implement Money Weather forecasting
5. Create Coach chat interface
6. Add transaction history screen
7. Implement goals management
8. Build health score calculations

### 📋 Phase 2 (Future)
- Email ingestion
- Stock simulator
- FinBERT sentiment
- Zomato MCP integration
- Voice assistant
- Offer Inceptor

## Key Features (MVP Scope)

### Data Engine
- SMS transaction ingestion
- Transaction normalization & categorization
- Balance tracking
- Budget analysis

### Money Weather
- Cashflow forecasting (7/30/90 days)
- Cash burn simulator
- Event anticipation
- Subscription manager
- Emergency buffer tracking
- Split-second spending verdict

### Planner & Goals
- Monthly budget planning
- Goal management
- Financial monitor alerts

### Coach
- Chat-based financial coach
- Natural language responses
- Learning quizzes
- Fraud awareness module
- Credit card simulator

### Risk & Health
- Income volatility score
- Behavioral health score
- Basic tax estimates

## API Contracts

Backend endpoints (to be defined):
- `/api/transactions` - Transaction CRUD
- `/api/forecast` - Cashflow forecasting
- `/api/goals` - Goals management
- `/api/coach` - Coach chat endpoint
- `/api/health` - Health scores

## Testing

```bash
npm test
```

## Linting

```bash
npm run lint
```

## Notes

- The app is Android-first but iOS structure exists
- Firebase integration pending
- SMS module requires native implementation
- Backend API contracts to be finalized
- Design system strictly follows `designClaude.json`


