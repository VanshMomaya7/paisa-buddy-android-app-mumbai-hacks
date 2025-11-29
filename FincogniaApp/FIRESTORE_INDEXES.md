# Firestore Indexes Setup

## Required Indexes

Firestore requires composite indexes for queries that filter and order by multiple fields.

### 1. Transactions Collection Index

**Collection**: `transactions`

**Fields**:
- `userId` (Ascending)
- `timestamp` (Descending)

**Query Scope**: Collection

**Why**: Used to fetch user transactions ordered by timestamp

### Quick Setup

1. **Option A: Use the Error Link**
   - When you see the error, click the link provided in the error message
   - It will take you directly to Firebase Console with the index pre-configured
   - Click "Create Index"

2. **Option B: Manual Setup**
   - Go to [Firebase Console](https://console.firebase.google.com)
   - Select your project: `fincogina`
   - Navigate to: Firestore Database → Indexes
   - Click "Create Index"
   - Collection ID: `transactions`
   - Add fields:
     - Field: `userId`, Order: Ascending
     - Field: `timestamp`, Order: Descending
   - Query scope: Collection
   - Click "Create"

### Index Creation Time

- Index creation usually takes 1-5 minutes
- You'll see a status indicator in Firebase Console
- The app will work once the index is built

### Other Indexes (Already Documented)

See `docs/firestore-schema.md` for complete list of recommended indexes:
- `rawMessages`: userId + receivedAt
- `alerts`: userId + read + createdAt
- `goals`: userId + createdAt
- etc.


