# Firebase Setup Guide

## Prerequisites

1. Create a Firebase project at https://console.firebase.google.com
2. Enable Authentication (Email/Password)
3. Create a Firestore database
4. Get your Firebase configuration

## Android Setup

### 1. Download google-services.json

1. Go to Firebase Console > Project Settings
2. Under "Your apps", select Android app (or add one)
3. Package name: `com.fincogniaapp`
4. Download `google-services.json`
5. Place it in: `android/app/google-services.json`

**Note**: React Native Firebase automatically reads configuration from `google-services.json` on Android. No additional code configuration needed!

## Firestore Security Rules

Set up basic security rules in Firebase Console > Firestore Database > Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only read/write their own user document
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Users can only access their own data
    match /rawMessages/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /transactions/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /goals/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /forecasts/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /alerts/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /healthScores/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /quizzes/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    match /journals/{document} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
  }
}
```

## Firestore Indexes

**IMPORTANT**: Firestore requires composite indexes for queries that filter and order by multiple fields.

### Quick Setup (Recommended)

When you see an index error in the app, **click the link in the error message**. It will take you directly to Firebase Console with the index pre-configured - just click "Create Index"!

### Manual Setup

Create the following indexes in Firebase Console > Firestore Database > Indexes:

1. **transactions** (REQUIRED - App won't work without this):
   - Collection: `transactions`
   - Fields: 
     - `userId` (Ascending)
     - `timestamp` (Descending)
   - Query scope: Collection
   - **Status**: Click the error link or create manually

2. **rawMessages**:
   - Collection: `rawMessages`
   - Fields: `userId` (Ascending), `receivedAt` (Descending)
   - Query scope: Collection

3. **alerts**:
   - Collection: `alerts`
   - Fields: `userId` (Ascending), `read` (Ascending), `createdAt` (Descending)
   - Query scope: Collection

### Index Creation Time

- Indexes usually take 1-5 minutes to build
- You'll see status in Firebase Console
- App will work once index is ready

## Testing

1. Run the app: `npm run android`
2. Try registering a new account
3. Check Firebase Console > Authentication to see the new user
4. Check Firestore Database to see the user document in `users` collection

## Troubleshooting

### "Firebase App not initialized"
- Make sure `google-services.json` is in `android/app/`
- Rebuild the app: `cd android && ./gradlew clean && cd .. && npm run android`

### "Permission denied" in Firestore
- Check security rules are set correctly
- Verify user is authenticated
- Check that `userId` field matches `auth.uid`

### Build errors
- Make sure Google Services plugin is applied in `android/app/build.gradle`
- Sync Gradle files in Android Studio

