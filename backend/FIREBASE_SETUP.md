# Firebase Admin SDK Setup Guide

The backend needs Firebase Admin SDK configured to access Firestore and fetch transaction data for the agent.

## Setup Options

### Option 1: Service Account Key File (Recommended for Development)

1. **Download your Firebase service account key:**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Select your project
   - Go to Project Settings > Service Accounts
   - Click "Generate New Private Key"
   - Download the JSON file

2. **Place the file:**
   - Rename the downloaded file to `firebase-service-account.json`
   - Place it in `backend/config/firebase-service-account.json`
   - **Important:** This file is gitignored and should NOT be committed

3. **Restart the backend server**

### Option 2: Environment Variables (For Production)

Add these to your `.env` file in the `backend/` directory:

```env
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

**Note:** Replace the values with your actual Firebase credentials from the service account key JSON file.

## Verification

After setup, restart your backend server. You should see:
```
[Firebase Admin] Initialized with service account key
```

Or:

```
[Firebase Admin] Initialized with environment variables
```

If you see:
```
[Firebase Admin] No service account key found. User email fetching will fail.
```

Then the setup is incomplete.

## Impact

Without Firebase Admin SDK configured:
- ❌ Agent cannot fetch transaction history
- ❌ Agent cannot analyze financial activity ("explain my week" won't work)
- ❌ Agent cannot check affordability ("can I buy this?" won't work)
- ❌ Agent cannot provide month stabilization plans

Other features still work:
- ✅ Generic chat conversations
- ✅ Policy advice
- ✅ Tax help
- ✅ Fraud quiz

## Security Note

**Never commit your service account key to git!** It's already in `.gitignore`, but double-check that:
- `backend/config/firebase-service-account.json` is in `.gitignore`
- Never share your service account credentials publicly

