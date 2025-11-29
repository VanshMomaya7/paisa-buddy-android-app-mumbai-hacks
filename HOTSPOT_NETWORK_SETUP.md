# Hotspot Network Setup Guide

## Your Network Setup

- **Android Device**: Connected to Airtel mobile data
- **PC**: Connected to Android device's hotspot

In this configuration, the PC is on a network created by your Android device's hotspot.

## Finding Your PC's IP Address

### Windows:
```powershell
ipconfig
```

Look for the network adapter that shows your Android hotspot connection. It might be named:
- "Wireless LAN adapter Wi-Fi"
- "Local Area Connection"
- Or similar

Find the **IPv4 Address** under that adapter. It will typically be:
- `192.168.43.x` (most common for Android hotspots)
- `192.168.137.x` (some devices)
- `192.168.0.x`

### Example Output:
```
Wireless LAN adapter Wi-Fi:
   IPv4 Address. . . . . . . . . . . : 192.168.43.100
```

In this case, `192.168.43.100` is your PC's IP address on the hotspot network.

## Updating Configuration

1. **Update `FincogniaApp/src/config/env.ts`:**
   ```typescript
   const PHYSICAL_DEVICE_IP = '192.168.43.100'; // Your PC's IP on hotspot
   ```

2. **Restart the React Native app** after changing the IP

## Testing Connectivity

### On Android Device Browser:
1. Open Chrome or any browser on your Android device
2. Navigate to: `http://192.168.43.100:3000/health`
   (Replace with your actual IP)
3. You should see: `{"status":"ok","service":"sms-parser"}`

If this works, the app will also work!

## Important Notes

✅ **Good:** PC and device are on the same network (hotspot)
✅ **Good:** Device can directly access PC's IP address

⚠️ **Note:** 
- Make sure the backend server is running (`cd backend && npm start`)
- No firewall blocking needed (same network)
- The IP might change if you disconnect/reconnect hotspot

## Troubleshooting

### Can't access backend from device browser:
- Check PC's IP address again (might have changed)
- Ensure backend is running on port 3000
- Try `http://192.168.43.1:3000/health` (hotspot's IP, if PC is gateway)

### IP address changes:
- Hotspot IPs can change when you reconnect
- Re-run `ipconfig` to get new IP
- Update `env.ts` with new IP
- Restart the app


