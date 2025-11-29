# Document Analysis Debugging Guide

## Issue: Document analysis not showing results

If document uploads but no summary/understanding appears, follow these steps:

## Step 1: Check Backend Logs

**On your PC, check the backend terminal where `npm start` is running.**

You should see logs like:
```
[Server] Analyzing document for user xxx, size: 123456 bytes, type: image/jpeg
[Server] Image base64 length: 123456 characters
[Gemini Client] Raw response structure: [...]
[Gemini Client] Parsed JSON successfully
[Gemini Client] Final result: {...}
[Server] Analysis complete. Doc type: insurance_policy, Summary length: 150
```

**If you see errors:**
- Check for `Gemini API error` - means API call failed
- Check for `JSON parse error` - means response format is wrong
- Check for `No text in Gemini response` - means API returned empty response

## Step 2: Check React Native Logs

**In your React Native app logs (Metro bundler or device logs):**

You should see:
```
[Document Tools] Starting document analysis...
[Document Tools] Analysis complete: {...}
[Document Tools] ✅ Result state set successfully
[Document Tools] Result docType: insurance_policy
[Document Tools] Result summary length: 150
```

**If you see errors:**
- `Network request failed` - Backend not accessible (check IP address)
- `Analysis Failed` - Backend returned error
- `No result received` - Service didn't return data

## Step 3: Verify Backend is Running

**Critical:** The backend server MUST be running!

```powershell
cd D:\Fincognia-Mum\backend
npm start
```

Should see:
```
SMS Parser Server running on port 3000
```

## Step 4: Test Backend Endpoint Directly

**From your PC browser:**
- Go to: `http://localhost:3000/health`
- Should see: `{"status":"ok","service":"sms-parser"}`

**From your Android device browser:**
- Go to: `http://10.57.208.145:3000/health`
- Should see: `{"status":"ok","service":"sms-parser"}`

If this doesn't work, the backend isn't accessible from your device.

## Step 5: Common Issues and Fixes

### Issue 1: "Network request failed"
**Cause:** Device can't reach backend server

**Fix:**
1. Check backend is running (`npm start` in backend folder)
2. Verify IP address in `FincogniaApp/src/config/env.ts` matches your PC's IP
3. Test from device browser first (see Step 4)

### Issue 2: Backend receives request but no response
**Cause:** Gemini API error or timeout

**Fix:**
1. Check backend logs for Gemini API errors
2. Verify `GEMINI_API_KEY` in `backend/.env` is correct
3. Check image size (should be < 10MB)

### Issue 3: Result state set but UI doesn't update
**Cause:** React state update issue

**Fix:**
1. Check React Native logs for state updates
2. Try scrolling down - result might be below viewport
3. Check if result card component is rendering correctly

### Issue 4: Empty or invalid result
**Cause:** Gemini API returned unexpected format

**Fix:**
1. Check backend logs for parsing errors
2. Try with a clearer, higher quality image
3. Ensure document is clearly visible in image

## Step 6: Manual Testing

1. **Upload a document image**
2. **Click "Analyze Document"**
3. **Watch backend terminal** - should see request received
4. **Watch React Native logs** - should see state updates
5. **Check UI** - result should appear below upload card

## Debugging Checklist

- [ ] Backend server is running
- [ ] Backend health check works from device browser
- [ ] Image upload succeeds (see preview)
- [ ] Backend receives request (see logs)
- [ ] Gemini API responds (see backend logs)
- [ ] Result is parsed correctly (see backend logs)
- [ ] React Native receives result (see app logs)
- [ ] Result state is set (see app logs)
- [ ] UI updates to show result (check screen)

## Still Not Working?

1. **Clear app data** and restart
2. **Restart backend server**
3. **Check network connectivity** between device and PC
4. **Try a different document image** (clearer, simpler)
5. **Check all console logs** (backend + React Native) for error messages


