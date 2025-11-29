# Hotspot Network Setup - Step by Step

## Your Network Configuration
- **Android Device**: On Airtel mobile data + hosting hotspot
- **PC**: Connected to Android's hotspot
- **PC IP**: `10.57.208.145` (already configured)

## Critical Steps to Fix Network Error

### Step 1: Ensure Backend Server is Running ⚠️

**This is the #1 cause of "Network request failed" errors!**

Open a new terminal on your PC and run:
```powershell
cd D:\Fincognia-Mum\backend
npm install
npm start
```

**You MUST see:**
```
SMS Parser Server running on port 3000
Health check: http://localhost:3000/health
```

**Keep this terminal window open!** The backend must stay running.

### Step 2: Verify Backend Works Locally

On your PC, open browser and go to:
- `http://localhost:3000/health`

Should show: `{"status":"ok","service":"sms-parser"}`

If this doesn't work, the backend has errors - check the terminal.

### Step 3: Test Connectivity from Android Device

**On your Android device:**

1. Open Chrome browser
2. Type in address bar: `http://10.57.208.145:3000/health`
3. Press Enter

**Expected result:**
- Should show: `{"status":"ok","service":"sms-parser"}` ✅
- This means connectivity works!

**If it doesn't work:**
- Connection blocked or wrong IP
- Try these steps below

### Step 4: Find Correct IP (if browser test failed)

**On your PC, run:**
```powershell
ipconfig
```

Look for the adapter connected to your Android hotspot. The IPv4 address shown there is what you need.

**Common hotspot IP ranges:**
- `192.168.43.xxx` (most common)
- `192.168.137.xxx`
- `10.57.208.xxx` (your current one)

**Update `FincogniaApp/src/config/env.ts`** with the correct IP:
```typescript
const PHYSICAL_DEVICE_IP = '192.168.43.XXX'; // Replace with actual IP
```

### Step 5: Restart App

After changing IP:
1. Stop React Native app
2. Restart: `npm run android`
3. Try document upload again

## Quick Troubleshooting

### "Network request failed" - Most Likely Causes:

1. **Backend not running** (90% of cases)
   - ✅ Solution: Start backend with `cd backend && npm start`

2. **Wrong IP address**
   - ✅ Solution: Test in device browser first, then update `env.ts`

3. **Firewall blocking**
   - ✅ Solution: Temporarily disable Windows Firewall or allow port 3000

4. **Hotspot isolation enabled**
   - ✅ Solution: Disable "AP Isolation" in Android hotspot settings

## Success Test

When everything works:
- ✅ Backend shows "Server running on port 3000"
- ✅ PC browser shows `{"status":"ok"}` at `localhost:3000/health`
- ✅ Android browser shows `{"status":"ok"}` at `http://PC_IP:3000/health`
- ✅ Document upload in app works!

