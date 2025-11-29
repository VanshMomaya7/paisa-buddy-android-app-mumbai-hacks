# Document Assistant Feature - Setup Guide

## Overview

The Document Assistant feature allows users to:
1. **Understand Documents**: Upload a single financial document (loan, insurance, policy, etc.) and get AI-powered analysis
2. **Compare Policies**: Upload two policy documents and get a side-by-side comparison

## Installation Requirements

### Backend Dependencies

The backend already includes all necessary dependencies. If you need to reinstall:

```bash
cd backend
npm install
```

Key dependency added:
- `multer`: For handling file uploads

### Frontend Dependencies

You need to install `react-native-image-picker` for image selection:

```bash
cd FincogniaApp
npm install react-native-image-picker
```

For Android, also add to `android/app/build.gradle`:

```gradle
android {
    defaultConfig {
        // ... existing config
    }
    packagingOptions {
        pickFirst 'lib/x86/libc++_shared.so'
        pickFirst 'lib/x86_64/libc++_shared.so'
        pickFirst 'lib/armeabi-v7a/libc++_shared.so'
        pickFirst 'lib/arm64-v8a/libc++_shared.so'
    }
}
```

Then rebuild the app:

```bash
cd android
./gradlew clean
cd ..
npm run android
```

## Features Implemented

### 1. Backend Endpoints

**`/api/analyze-document`**
- Accepts: `userId` (form field) + `file` (image file)
- Returns: `DocumentAnalysisResult` with docType, summary, keyFigures, risks, actions

**`/api/compare-policies`**
- Accepts: `userId` (form field) + `fileA` + `fileB` (image files)
- Returns: `PolicyComparisonResult` with policy summaries and comparison

### 2. Frontend Components

**DocumentUploadCard**: Allows image upload with preview
**AnalysisResultCard**: Displays document analysis results
**PolicyCard**: Displays single policy summary
**ComparisonResultCard**: Displays comparison verdict

### 3. Screen

**DocumentToolsScreen**: Main screen with mode toggle (Understand/Compare)

### 4. Services

**documentAnalysisService.ts**: Handles API calls for document analysis
**imagePicker.ts**: Utility for selecting images from camera/gallery

## File Structure

```
FincogniaApp/
├── src/
│   ├── screens/
│   │   ├── DocumentToolsScreen.tsx          ✅ Main screen
│   │   └── CoachScreen.tsx                  ✅ Updated with card
│   ├── components/
│   │   ├── documentAnalysis/
│   │   │   ├── DocumentUploadCard.tsx       ✅
│   │   │   ├── AnalysisResultCard.tsx       ✅
│   │   │   ├── PolicyCard.tsx               ✅
│   │   │   ├── ComparisonResultCard.tsx     ✅
│   │   │   └── index.ts                     ✅
│   │   └── coach/
│   │       └── DocumentToolsCard.tsx        ✅
│   ├── services/
│   │   └── documentAnalysisService.ts       ✅
│   ├── utils/
│   │   └── imagePicker.ts                   ✅
│   ├── config/
│   │   └── env.ts                           ✅ Updated with new endpoints
│   └── types/
│       └── navigation.ts                    ✅ Updated with DocumentTools route
│
backend/
├── documentAnalysisClient.js                ✅ Gemini multimodal client
├── server.js                                ✅ Updated with new endpoints
└── package.json                             ✅ Updated with multer
```

## Usage

1. Navigate to **Coach** tab
2. Tap on **"Document Assistant"** card
3. Choose mode:
   - **Understand Document**: Upload one document, get analysis
   - **Compare Policies**: Upload two policies, get comparison
4. Upload image(s) from camera or gallery
5. Tap "Analyze" or "Compare" button
6. View results with key insights

## Configuration

Make sure your backend is running and `GEMINI_API_KEY` is set in `backend/.env`:

```env
GEMINI_API_KEY=your_api_key_here
PORT=3000
```

The backend URL is configured in `FincogniaApp/src/config/env.ts` - update `PHYSICAL_DEVICE_IP` for physical devices.

## Testing

1. Start backend server:
   ```bash
   cd backend
   npm start
   ```

2. Run React Native app:
   ```bash
   cd FincogniaApp
   npm run android
   ```

3. Test flow:
   - Upload a document image
   - Wait for analysis
   - Check results display correctly

## Notes

- Image size limit: 10MB
- Supported formats: JPEG, PNG
- Analysis uses Gemini 2.5 Flash multimodal model
- Results include confidence scores
- All UI follows design tokens from `designTokens.ts`

