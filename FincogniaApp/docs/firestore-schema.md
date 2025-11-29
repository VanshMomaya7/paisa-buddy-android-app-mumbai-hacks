# Firestore Schema Documentation

Complete schema definitions for all Firestore collections in Fincognia.

## Collections

### 1. `users`

User profile documents.

```typescript
{
  uid: string;                    // Firebase Auth UID (document ID)
  email: string;
  fullName: string | null;
  createdAt: number;              // Timestamp
  updatedAt: number;              // Timestamp
  onboardingComplete: boolean;
  incomeType: "gig" | "freelance" | "salaried" | "mixed" | null;
  fixedObligations: number;      // Monthly fixed expenses
  dependents: number;
  riskTolerance: "low" | "medium" | "high" | null;
  priorities: string[];           // User's financial priorities
}
```

**Indexes**: None required for MVP

---

### 2. `rawMessages`

Raw SMS/Email messages before parsing.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  sender: string;                 // Phone number or email address
  body: string;                   // Full message content
  receivedAt: number;             // Timestamp when message was received
  source: "sms" | "email";        // Source type
  parsedTransactionId: string | null;  // Reference to transactions.id if parsed
  createdAt: number;              // Timestamp when saved to Firestore
}
```

**Indexes**:
- `userId` (ascending) + `receivedAt` (descending) - for user message history
- `userId` (ascending) + `parsedTransactionId` (ascending) - for finding unparsed messages

---

### 3. `transactions`

Normalized transaction records.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  timestamp: number;               // Transaction timestamp
  amount: number;                  // Amount (positive for credit, negative for debit)
  type: "credit" | "debit";
  merchant: string | null;        // Merchant name
  category: string | null;         // Transaction category
  source: "sms" | "email" | "manual";
  rawMessageId: string | null;    // Reference to rawMessages.id if from SMS/email
  isRecurring: boolean;            // Detected recurring transaction
  account: string | null;          // Account identifier
  createdAt: number;              // Timestamp when saved to Firestore
  updatedAt: number;              // Timestamp when last updated
}
```

**Indexes**:
- `userId` (ascending) + `timestamp` (descending) - for transaction history
- `userId` (ascending) + `category` (ascending) - for category filtering
- `userId` (ascending) + `type` (ascending) + `timestamp` (descending) - for type filtering

---

### 4. `goals`

Financial goals.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  name: string;                   // Goal name (e.g., "Emergency Fund")
  targetAmount: number;            // Target amount
  targetDate: number;              // Target date timestamp
  currentAmount: number;           // Current saved amount
  monthlyContribution: number;    // Recommended monthly contribution
  createdAt: number;              // Timestamp
  updatedAt: number;              // Timestamp
}
```

**Indexes**:
- `userId` (ascending) + `createdAt` (descending) - for user goals list

---

### 5. `forecasts`

Cashflow forecasts.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  period: "7d" | "30d" | "90d";   // Forecast period
  forecasts: Array<{              // Array of daily forecasts
    date: number;                 // Timestamp for the day
    predictedBalance: number;     // Predicted balance
    confidence: number;           // Confidence score 0-1
  }>;
  riskLevel: "low" | "medium" | "high";
  createdAt: number;              // Timestamp when forecast was generated
}
```

**Indexes**:
- `userId` (ascending) + `createdAt` (descending) - for latest forecasts

---

### 6. `alerts`

Financial alerts and notifications.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  type: "overspending" | "shortfall" | "subscription" | "bill" | "goal" | "general";
  severity: "low" | "medium" | "high";
  title: string;
  message: string;                // Detailed message
  actionUrl: string | null;       // Optional deep link or action
  read: boolean;                  // Whether user has read the alert
  createdAt: number;              // Timestamp
}
```

**Indexes**:
- `userId` (ascending) + `read` (ascending) + `createdAt` (descending) - for unread alerts
- `userId` (ascending) + `createdAt` (descending) - for all alerts

---

### 7. `healthScores`

Financial health scores.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  overall: number;                // Overall score 0-100
  volatility: number;             // Income volatility score
  behavioral: number;             // Behavioral score
  breakdown: {
    billPayments: number;         // Score component
    overspending: number;          // Score component
    subscriptions: number;        // Score component
    bufferDays: number;            // Score component
  };
  calculatedAt: number;          // Timestamp when score was calculated
}
```

**Indexes**:
- `userId` (ascending) + `calculatedAt` (descending) - for score history

---

### 8. `quizzes`

Quiz results and progress.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  quizType: "budgeting" | "debt" | "savings" | "fraud";
  score: number;                  // Score out of 100
  totalQuestions: number;
  correctAnswers: number;
  answers: Array<{                // User's answers
    questionId: string;
    selectedAnswer: string;
    isCorrect: boolean;
  }>;
  completedAt: number;            // Timestamp
}
```

**Indexes**:
- `userId` (ascending) + `completedAt` (descending) - for quiz history
- `userId` (ascending) + `quizType` (ascending) - for quiz type filtering

---

### 9. `journals`

Journal entries from prompts.

```typescript
{
  id: string;                     // Auto-generated document ID
  userId: string;                 // Reference to users.uid
  prompt: string;                 // The prompt/question
  response: string;                // User's journal entry
  category: string | null;        // Linked category if applicable
  period: string | null;          // Time period (e.g., "2024-11")
  createdAt: number;              // Timestamp
}
```

**Indexes**:
- `userId` (ascending) + `createdAt` (descending) - for journal history

---

## Security Rules (Firestore)

Basic security rules structure (to be implemented in Firebase Console):

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only read/write their own user document
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Users can only access their own data
    match /{collection}/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
  }
}
```

---

## Notes

- All timestamps are stored as Unix timestamps (milliseconds since epoch)
- Document IDs are auto-generated by Firestore unless specified
- All collections require `userId` for multi-tenancy
- Indexes should be created in Firebase Console when queries require them


