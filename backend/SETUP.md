# Backend Setup Guide

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Create `.env` file:**
   The `.env` file should already exist with:
   ```
   GEMINI_API_KEY=AIzaSyBxGdu4KE2_AHIiy4pCY-VDlWMBynvAdPk
   PORT=3000
   ```

3. **Start the server:**
   ```bash
   npm start
   ```

   Server will run on `http://localhost:3000`

## Testing

Test the health endpoint:
```bash
curl http://localhost:3000/health
```

## For Android Emulator

The React Native app is configured to use `http://10.0.2.2:3000` which maps to `localhost:3000` on your development machine.

## For Physical Device

If testing on a physical device, update `FincogniaApp/src/config/env.ts`:
- Change `BACKEND_BASE_URL` to your computer's IP address (e.g., `http://192.168.1.100:3000`)
- Make sure your device and computer are on the same network
- Ensure firewall allows connections on port 3000


