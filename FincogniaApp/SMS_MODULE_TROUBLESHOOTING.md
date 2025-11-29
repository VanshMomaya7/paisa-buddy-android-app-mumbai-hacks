# SMS Module Troubleshooting

## Issue: "SMS module is only available on Android" or Native Module Not Found

This error means the native Kotlin module isn't being detected by React Native.

## Solution: Rebuild the App

Native modules require a **full rebuild** of the Android app. Here's how:

### Step 1: Clean Build
```bash
cd android
./gradlew clean
cd ..
```

### Step 2: Rebuild and Run
```bash
npm run android
```

Or if that doesn't work:
```bash
cd android
./gradlew assembleDebug
cd ..
npx react-native run-android
```

## Verify Module is Registered

After rebuilding, check the console logs. You should see:
```
[SmsModule] Available native modules: [...]
[SmsModule] NativeSmsModule exists: true
```

If you still see `NativeSmsModule exists: false`, check:

1. **MainApplication.kt** - Make sure `SmsPackage()` is added to packages
2. **SmsPackage.kt** - Make sure it exists and exports `SmsModule`
3. **SmsModule.kt** - Make sure `getName()` returns "SmsModule"

## Common Issues

### Issue: Module still not found after rebuild
- **Solution**: Close Metro bundler, clean build, restart:
  ```bash
  # Stop Metro (Ctrl+C)
  cd android
  ./gradlew clean
  cd ..
  rm -rf node_modules
  npm install
  npm start -- --reset-cache
  # In another terminal:
  npm run android
  ```

### Issue: Build errors in Kotlin
- Check Android Studio for compilation errors
- Make sure Kotlin is properly configured in `build.gradle`

### Issue: Permission denied
- Make sure `READ_SMS` permission is in `AndroidManifest.xml`
- Grant permission in device settings: Settings → Apps → Fincognia → Permissions → SMS

## Testing

After rebuild, try importing SMS again. Check console for:
- `[SmsModule] NativeSmsModule exists: true` ✅
- `[SmsModule] Calling native readSms...` ✅
- `Found X SMS messages` ✅

If you see these, the module is working!


