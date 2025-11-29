# Document Assistant - Network Request Failed Troubleshooting

## Error: "Network request failed"

This error occurs when the React Native app cannot reach the backend server. Follow these steps:

### 1. Check Backend Server is Running

**Start the backend server:**
```bash
cd backend
npm install  # If you haven't installed multer yet
npm start
```

You should see:
```
SMS Parser Server running on port 3000
Health check: http://localhost:3000/health
```

### 2. Verify Backend is Accessible

**On your computer, open a browser and visit:**
- `http://localhost:3000/health`

You should see: `{"status":"ok","service":"sms-parser"}`

**On your Android device browser, visit:**
- `http://10.57.208.145:3000/health` (or your actual IP)

If this doesn't work, the device cannot reach the backend.

### 3. Check IP Address Configuration

**Find your computer's IP address:**
```bash
# Windows
ipconfig

# Look for "IPv4 Address" under your active network adapter
# Example: 192.168.1.100 or 10.57.208.145
```

**Update `FincogniaApp/src/config/env.ts`:**
```typescript
const PHYSICAL_DEVICE_IP = 'YOUR_ACTUAL_IP_HERE'; // Update this!
```

**Important:** This IP must match your computer's current IP address.

### 4. Verify Network Connection

- ✅ Computer and Android device must be on the **same WiFi network**
- ✅ USB connection alone is not enough - you need WiFi
- ✅ Check firewall allows port 3000 (Windows Defender Firewall)

### 5. Test Backend Endpoints

**Check if backend endpoints are working:**

Test analyze-document endpoint (you'll need to use a tool like Postman or curl):
```bash
# Check if server responds
curl http://localhost:3000/health
```

### 6. Common Issues

**Issue: Backend not running**
- Solution: Start backend with `cd backend && npm start`

**Issue: Wrong IP address**
- Solution: Update `PHYSICAL_DEVICE_IP` in `env.ts`

**Issue: Firewall blocking**
- Solution: Allow port 3000 through Windows Firewall

**Issue: Different networks**
- Solution: Ensure device and computer are on same WiFi

**Issue: Backend crashed**
- Solution: Check backend console for errors, restart server

### 7. Debug Steps

1. **Check console logs:**
   - Look for `[Document Analysis] API URL:` in React Native logs
   - Verify the URL matches your backend

2. **Test connectivity from device:**
   - Open browser on Android device
   - Go to `http://YOUR_IP:3000/health`
   - If this doesn't work, fix network/firewall first

3. **Check backend logs:**
   - Backend should show requests when app tries to connect
   - If no requests appear, connectivity issue

### 8. Quick Fix Checklist

- [ ] Backend server is running (`cd backend && npm start`)
- [ ] Backend shows "Server running on port 3000"
- [ ] IP address in `env.ts` matches computer's IP
- [ ] Device and computer on same WiFi
- [ ] Firewall allows port 3000
- [ ] Can access `http://IP:3000/health` from device browser
- [ ] Backend logs show incoming requests (if app connects)

### 9. If Still Not Working

Check React Native Metro bundler logs for:
- `[Document Analysis] API URL: ...`
- Network error details

The URL should be: `http://YOUR_IP:3000/api/analyze-document`

