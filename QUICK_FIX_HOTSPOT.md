# Quick Fix for Hotspot Network Setup

## Your Setup
- Android device: Running on Airtel network + hosting hotspot
- PC: Connected to Android's hotspot
- Current IP configured: `10.57.208.145`

## Immediate Steps to Fix Network Error

### 1. Start Backend Server (IMPORTANT!)

**On your PC, open a new terminal:**
```powershell
cd D:\Fincognia-Mum\backend
npm install
npm start
```

**You must see:**
```
SMS Parser Server running on port 3000
Health check: http://localhost:3000/health
```

**Keep this terminal open** - the backend must be running!

### 2. Test Backend from PC Browser

Open browser on PC and go to:
- `http://localhost:3000/health`

Should show: `{"status":"ok","service":"sms-parser"}`

### 3. Find Correct IP Address

**The critical step:** When PC is on Android hotspot, we need the IP from the hotspot adapter.

Run on PC:
```powershell
ipconfig
```

**Look for:**
- Adapter connected to your Android hotspot (might show hotspot name)
- Find its **IPv4 Address**
- Common ranges:
  - `192.168.43.xxx` (most Android hotspots)
  - `192.168.137.xxx` 
  - `10.57.208.xxx` (your current one)

### 4. Test from Android Device Browser

**On your Android device:**
1. Open Chrome browser
2. Make sure mobile data is ON (for browser to work)
3. Go to: `http://10.57.208.145:3000/health`

**If you see `{"status":"ok","service":"sms-parser"}`:**
- ✅ Connection works!
- The app should work now

**If you get error or can't connect:**
- Try these IPs from step 3:
  - `http://192.168.43.1:3000/health` (hotspot gateway)
  - `http://[IP_FROM_STEP_3]:3000/health`

### 5. Update App Configuration (if needed)

If a different IP worked in browser, update:

**File:** `FincogniaApp/src/config/env.ts`
```typescript
const PHYSICAL_DEVICE_IP = '192.168.43.XXX'; // Use IP that worked in browser
```

Then restart the React Native app.

## Most Common Issues

### Backend Not Running
- **Symptom:** Network request failed immediately
- **Fix:** Start backend server (`cd backend && npm start`)

### Wrong IP Address
- **Symptom:** Can't access from device browser
- **Fix:** Find correct IP from `ipconfig`, test in browser first

### Mobile Data vs Hotspot Network
- **Symptom:** Device browser uses mobile data, can't reach PC
- **Fix:** Ensure hotspot data sharing is enabled, or test connectivity carefully

## Success Checklist

- [ ] Backend server running (terminal shows "Server running on port 3000")
- [ ] Can access `http://localhost:3000/health` from PC browser
- [ ] Can access `http://PC_IP:3000/health` from Android device browser
- [ ] IP address in `env.ts` matches working IP from browser test
- [ ] React Native app restarted after IP change

## Next Steps

Once browser test works, the app will work too!

If still having issues, check:
1. Backend console logs (should show incoming requests)
2. React Native logs (check the exact API URL being called)
3. Network connectivity (ping PC from device, if possible)


