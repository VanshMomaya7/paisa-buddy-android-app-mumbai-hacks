# App Icon Setup Guide - PaisaBuddy

This guide will help you set up the PaisaBuddy logo as your app icon for both Android and iOS.

## Source Image
The PaisaBuddy logo is located at: `src/icons/paisa-buddy-logo.jpeg`

## Required Icon Sizes

### Android Icons

You need to create icons in the following sizes and place them in the respective folders:

#### Regular Icons (ic_launcher.png):
- **mdpi**: 48x48 px → `android/app/src/main/res/mipmap-mdpi/ic_launcher.png`
- **hdpi**: 72x72 px → `android/app/src/main/res/mipmap-hdpi/ic_launcher.png`
- **xhdpi**: 96x96 px → `android/app/src/main/res/mipmap-xhdpi/ic_launcher.png`
- **xxhdpi**: 144x144 px → `android/app/src/main/res/mipmap-xxhdpi/ic_launcher.png`
- **xxxhdpi**: 192x192 px → `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png`

#### Round Icons (ic_launcher_round.png):
- **mdpi**: 48x48 px → `android/app/src/main/res/mipmap-mdpi/ic_launcher_round.png`
- **hdpi**: 72x72 px → `android/app/src/main/res/mipmap-hdpi/ic_launcher_round.png`
- **xhdpi**: 96x96 px → `android/app/src/main/res/mipmap-xhdpi/ic_launcher_round.png`
- **xxhdpi**: 144x144 px → `android/app/src/main/res/mipmap-xxhdpi/ic_launcher_round.png`
- **xxxhdpi**: 192x192 px → `android/app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.png`

### iOS Icons

Place these in: `ios/FincogniaApp/Images.xcassets/AppIcon.appiconset/`

- **20x20@2x**: 40x40 px
- **20x20@3x**: 60x60 px
- **29x29@2x**: 58x58 px
- **29x29@3x**: 87x87 px
- **40x40@2x**: 80x80 px
- **40x40@3x**: 120x120 px
- **60x60@2x**: 120x120 px
- **60x60@3x**: 180x180 px
- **1024x1024**: 1024x1024 px (App Store)

## Quick Setup Options

### Option 1: Use Online Tool (Easiest)

1. Go to: https://appicon.co or https://www.appicon.build
2. Upload `src/icons/paisa-buddy-logo.jpeg`
3. Download the generated icons
4. Extract and place them in the correct folders as listed above

### Option 2: Use Android Asset Studio (Android Only)

1. Go to: https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html
2. Upload the logo image
3. Generate and download
4. Extract the mipmap folders to `android/app/src/main/res/`

### Option 3: Manual Using Image Editor

1. Open `src/icons/paisa-buddy-logo.jpeg` in an image editor (Photoshop, GIMP, etc.)
2. Convert to PNG format
3. Resize to each required size
4. Save with the correct filename in the correct folder

### Option 4: Use React Native Tools

You can use `react-native-asset` or similar tools to automatically generate icons.

## Notes

- All icons must be PNG format
- Icons should have transparent backgrounds (if applicable)
- For round icons on Android, ensure the content fits within a circular mask
- After replacing icons, rebuild the app:
  - Android: `npx react-native run-android`
  - iOS: `npx react-native run-ios`

## Verification

After setting up the icons:
1. Clean the build: `cd android && ./gradlew clean && cd ..`
2. Rebuild the app
3. Check the app icon appears correctly on your device

