# Salat Times Kirkuk — Android Build Guide

## Prerequisites
1. **Android Studio** (latest) — download from https://developer.android.com/studio
2. **Java 17** — bundled with Android Studio (or install separately)

## How to Build the APK

### Option A: Using Android Studio (Recommended)
1. Open Android Studio
2. Click **File → Open** and select this folder (`android build salat kirkuk`)
3. Wait for Gradle sync to complete
4. Click **Build → Build Bundle(s)/APK(s) → Build APK(s)**
5. The APK will be at: `app/build/outputs/apk/debug/app-debug.apk`

### Option B: Using Command Line
```bash
# Set ANDROID_HOME to your SDK location
set ANDROID_HOME=C:\Users\<YOU>\AppData\Local\Android\Sdk

# Build debug APK
gradlew.bat assembleDebug

# The APK will be at:
# app\build\outputs\apk\debug\app-debug.apk
```

### Option C: Release APK (signed)
```bash
# Build release APK
gradlew.bat assembleRelease
```

## App Details
- **Package**: `com.kirkuk.salattimes`
- **Min SDK**: 24 (Android 7.0 Nougat)
- **Target SDK**: 34 (Android 14)
- **Orientation**: Landscape (locked)
- **Language**: Kotlin + Jetpack Compose
- **Location**: Kirkuk, Iraq (35.478565, 44.401932)
- **Timezone**: UTC+3
- **Calculation Method**: Muslim World League (MWL)
