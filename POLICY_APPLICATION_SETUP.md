# Policy Application Feature Setup Guide

## Overview

Complete policy application flow with:
- 20-25 comprehensive form fields
- AI-powered auto-fill using Gemini (realistic data generation)
- Biometric authentication (fingerprint/passcode)
- PDF generation (form + policy + terms + signature)
- Email delivery via NodeMailer

## Frontend Setup

### 1. Biometric Library Installation

The `react-native-biometrics` package has been installed. For Android, you may need to link native modules:

```bash
cd FincogniaApp
npx react-native link react-native-biometrics
```

**Android Configuration:**

Add biometric permission to `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.USE_BIOMETRIC" />
<uses-permission android:name="android.permission.USE_FINGERPRINT" />
```

### 2. Rebuild the App

After installing biometric library, rebuild the app:

```bash
cd FincogniaApp
npm run android
```

## Backend Setup

### 1. Install Dependencies

All dependencies are already installed:
- ✅ `pdfkit` - PDF generation
- ✅ `nodemailer` - Email sending
- ✅ `firebase-admin` - Firebase Admin SDK

### 2. Firebase Admin SDK Configuration

**Option A: Service Account Key (Recommended)**

1. Go to Firebase Console → Project Settings → Service Accounts
2. Click "Generate New Private Key"
3. Download the JSON file
4. Save it as: `backend/config/firebase-service-account.json`
5. Add to `.gitignore`:

```gitignore
backend/config/firebase-service-account.json
```

**Option B: Environment Variables**

Add to `backend/.env`:

```
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=your-service-account-email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

### 3. Email Service Configuration (NodeMailer)

Add SMTP credentials to `backend/.env`:

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

**Gmail Setup:**

1. Enable 2-Factor Authentication on your Gmail account
2. Go to Google Account → Security → App Passwords
3. Generate an app password for "Mail"
4. Use this app password as `SMTP_PASS`

**For other email providers:**

- Outlook: `smtp-mail.outlook.com:587`
- Yahoo: `smtp.mail.yahoo.com:587`
- Custom SMTP: Update `SMTP_HOST` and `SMTP_PORT` accordingly

## Feature Flow

### 1. User Selects Policy

- User taps "Apply for This Policy" button on a `PolicyRecommendationCard`
- Navigates to `PolicyApplicationScreen` with policy details

### 2. Form Display

- Shows 20-25 comprehensive fields based on policy type:
  - Personal Information (7 fields)
  - Address Information (5 fields)
  - Policy-Specific Fields (5-8 fields)
  - Nominee Information (5 fields)
  - Payment Information (3 fields)
  - Declaration & Additional Details

### 3. Auto-fill with AI

- User taps "🤖 Auto-fill with AI" button
- Backend fetches user data from Firebase
- Gemini generates realistic, contextually matching data for missing fields
- Form populates automatically

### 4. Form Review & Edit

- User can review and edit any auto-filled fields
- Form validation ensures all required fields are filled

### 5. Biometric Authentication

- User taps "Sign & Submit Application"
- Biometric prompt appears (fingerprint/face ID)
- Falls back to device passcode if biometrics unavailable
- Creates digital signature metadata

### 6. PDF Generation & Email

- Backend generates comprehensive PDF with:
  - All form data
  - Policy details
  - Terms & conditions
  - Digital signature metadata
- Sends PDF via email to user's email address from Firebase

## Form Fields (20-25 Total)

### Personal Information (7 fields)
1. Full Name *
2. Date of Birth *
3. Gender *
4. Email *
5. Phone Number *
6. Alternate Phone
7. Aadhaar Number *

### Address Information (5 fields)
8. Current Address *
9. City *
10. State *
11. Pincode *
12. Permanent Address Same (toggle)

### Policy-Specific Fields (5-8 fields)

**Bike Insurance:**
- Bike Make *
- Bike Model *
- Registration Number *
- Year of Manufacture
- Engine CC

**Health Insurance:**
- Height
- Weight
- Blood Group
- Pre-existing Conditions
- Any Existing Health Insurance (toggle)
- Existing Policy Number (conditional)

**Accident Insurance:**
- Occupation
- Employment Type
- Preferred Coverage Amount

**Income Protection:**
- Monthly Income
- Occupation Details
- Disability History

### Nominee Information (5 fields)
13. Nominee Name *
14. Nominee Relationship *
15. Nominee Date of Birth
16. Nominee Phone Number
17. Nominee Address

### Payment Information (3 fields)
18. Payment Method *
19. Bank Account Number
20. IFSC Code

### Declaration & Additional (2 fields)
21. Declaration Consent (toggle) *
22. Medical Disclosure Consent (toggle)

**Additional Details:**
- How did you hear about us?
- Additional Notes

## Testing

### Test Auto-fill

1. Open Policy Advisor
2. Select a policy type, budget, priority
3. Get recommendations
4. Tap "Apply for This Policy"
5. Tap "Auto-fill with AI"
6. Verify form populates with realistic data

### Test Biometric

1. Fill or auto-fill the form
2. Tap "Sign & Submit Application"
3. Verify biometric prompt appears
4. Complete authentication
5. Check email for PDF

### Test Email

1. Complete form submission
2. Check email inbox
3. Verify PDF attachment
4. Open PDF and verify all sections are present

## Troubleshooting

### Biometric Not Working

- Ensure device has biometric hardware enabled
- Check Android permissions in AndroidManifest.xml
- Verify `react-native-biometrics` is properly linked
- Rebuild the app after installing the library

### Email Not Sending

- Verify SMTP credentials in `backend/.env`
- Check firewall allows SMTP port (587 or 465)
- For Gmail, ensure app password is used (not regular password)
- Check backend logs for error messages

### PDF Generation Fails

- Verify `pdfkit` is installed: `npm list pdfkit` in backend folder
- Check backend logs for PDF generation errors
- Ensure form data is properly formatted

### Firebase Admin Not Working

- Verify service account key file exists: `backend/config/firebase-service-account.json`
- Check file permissions
- Verify service account has Firestore read permissions
- Check backend logs for Firebase initialization errors

## Next Steps

1. Restart backend server
2. Test auto-fill with different policy types
3. Test biometric authentication on real device
4. Configure email service with your SMTP credentials
5. Test complete flow end-to-end

