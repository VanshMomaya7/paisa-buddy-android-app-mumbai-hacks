# Physical Android Device Setup Guide

When using a physical Android device (connected via USB), you need to configure the backend URL to use your computer's IP address instead of the emulator address.

## Step 1: Find Your Computer's IP Address

### Windows:
1. Open Command Prompt or PowerShell
2. Run: `ipconfig`
3. Look for "IPv4 Address" under your active network adapter (usually WiFi or Ethernet)
4. It will look like: `192.168.1.100` or `192.168.0.50`

### Mac/Linux:
1. Open Terminal
2. Run: `ifconfig` or `ip addr`
3. Look for "inet" address (usually starts with 192.168.x.x)

## Step 2: Update Backend URL

1. Open `FincogniaApp/src/config/env.ts`
2. Find the line: `const PHYSICAL_DEVICE_IP = '192.168.1.100';`
3. Replace `192.168.1.100` with your actual IP address from Step 1

Example:
```typescript
const PHYSICAL_DEVICE_IP = '192.168.0.50'; // Your actual IP
```

## Step 3: Start Backend Server

1. Open a terminal in the `backend/` folder
2. Run: `npm start`
3. You should see: "SMS Parser Server running on port 3000"

## Step 4: Ensure Same Network

- Your computer and Android phone must be on the **same WiFi network**
- USB connection alone is not enough for network communication

## Step 5: Check Firewall

### Windows:
1. Open Windows Defender Firewall
2. Allow Node.js or port 3000 through firewall
3. Or temporarily disable firewall for testing

## Step 6: Test Connection

1. On your phone, open a browser and go to: `http://YOUR_IP:3000/health`
   - Example: `http://192.168.1.100:3000/health`
2. You should see: `{"status":"ok","service":"sms-parser"}`
3. If this works, the app should also work

## Troubleshooting

### "Network request failed"
- ✅ Backend server is running
- ✅ IP address is correct in `env.ts`
- ✅ Phone and computer on same WiFi
- ✅ Firewall allows port 3000
- ✅ Try accessing health endpoint in phone browser first

### "Connection refused"
- Backend server might not be running
- Check: `cd backend && npm start`

### Still not working?
1. Check backend logs for incoming requests
2. Try restarting both backend server and React Native app
3. Verify IP address hasn't changed (some networks use DHCP)


