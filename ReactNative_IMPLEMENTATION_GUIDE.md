# Implementation Guide:

This guide walks you through integrating the `@finclusionaibuild/liveness-sdk` into an existing React Native/Expo app.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1: Install Dependencies](#step-1-install-dependencies)
4. [Step 2: Add Required Files](#step-2-add-required-files)
5. [Step 3: Configure Permissions](#step-3-configure-permissions)
6. [Step 4: Regenerate Native Code](#step-4-regenerate-native-code)
7. [Step 5: Integrate with Navigation](#step-5-integrate-with-navigation)
8. [Step 6: Connect to Your API/Auth](#step-6-connect-to-your-apiauth)
9. [Step 7: Build and Test](#step-7-build-and-test)
10. [Important Considerations](#important-considerations)
11. [Troubleshooting](#troubleshooting)
12. [Quick Checklist](#quick-checklist)

---

## Overview

The SDK runs in a WebView and loads from CDN. Integration involves:

1. Installing dependencies
2. Adding utility files and components
3. Configuring permissions
4. Regenerating native code
5. Integrating with your existing navigation and API

**Key Points:**

- The SDK loads from CDN (unpkg.com) - no bundling required
- Requires a **development build** (cannot use Expo Go)
- Runs in a WebView, so it won't interfere with existing features
- Needs camera/microphone permissions

---

## Prerequisites

Before starting, ensure you have:

- ✅ An existing React Native/Expo app
- ✅ Node.js installed
- ✅ Expo CLI installed
- ✅ Android Studio (for Android) or Xcode (for iOS)
- ✅ Development build capability (not just Expo Go)

**Check Your Setup:**

```bash
# Check Node.js version
node --version

# Check Expo CLI
npx expo --version

# Check if you have android/ios folders (bare workflow)
ls android ios
```

---

## Step 1: Install Dependencies

### 1.1 Install Required Packages

Run this command in your project root:

```bash
npm install @finclusionaibuild/liveness-sdk @tanstack/react-query expo-camera expo-http-server react-native-webview
```

**If you encounter peer dependency conflicts:**

```bash
npm install --legacy-peer-deps
```

### 1.2 Verify Installation

Check that packages are installed correctly:

```bash
npm list expo-http-server react-native-webview expo-camera @finclusionaibuild/liveness-sdk
```

**Expected Output:**

- `expo-http-server@^0.1.13`
- `react-native-webview@^13.15.0`
- `expo-camera@^17.0.10`
- `@finclusionaibuild/liveness-sdk@^1.0.3` (or your version)

---

## Step 2: Add Required Files

### 2.1 Create File Structure

Add these files to your existing project structure:

```
YourExistingApp/
├── src/
│   ├── components/          # Your existing components folder
│   │   └── LivenessWebView.tsx    # NEW: Add this
│   ├── screens/            # Your existing screens (optional)
│   │   └── LivenessScreen.tsx    # NEW: Optional example screen
│   └── utils/              # Your existing utils folder
│       ├── bundleLoader.ts        # NEW: Add this
│       ├── localServer.ts         # NEW: Add this
│       └── htmlTemplate.ts        # NEW: Add this (large file)
```

**Note:** Adapt the paths to match your existing project structure. If you use a different folder structure, adjust accordingly.

### 2.2 Copy File Contents

Open [ReactNative_IMPLEMENTATION_FILES.md](/ReactNative_IMPLEMENTATION_FILES.md) and copy each file's content:

1. **Copy `bundleLoader.ts` content** → Create `src/utils/bundleLoader.ts`
2. **Copy `localServer.ts` content** → Create `src/utils/localServer.ts`
3. **Copy `htmlTemplate.ts` content** → Create `src/utils/htmlTemplate.ts`
4. **Copy `LivenessWebView.tsx` content** → Create `src/components/LivenessWebView.tsx`
5. **(Optional) Copy `LivenessScreen.tsx` content** → Create `src/screens/LivenessScreen.tsx`

### 2.3 Update Version Numbers

After copying files, update the SDK version numbers to match your `package.json`:

**In `src/utils/bundleLoader.ts`:**

```typescript
// Update this line (currently shows @1.0.3)
return "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/index.esm.js";
```

**In `src/utils/htmlTemplate.ts`:**

```typescript
// Update these lines (currently show @1.0.3)
const sdkBundleURL =
  "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/index.esm.js";
const sdkCSSURL =
  "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/styles.css";
```

**Also update React Query version if needed:**

```typescript
// In htmlTemplate.ts, update if your version differs
<script src="https://unpkg.com/@tanstack/react-query@5.39.0/dist/umd/index.production.min.js"></script>
```

### 2.4 Update Import Paths

If your project structure differs, update import paths in `LivenessWebView.tsx`:

```typescript
// Adjust these paths to match your structure
import { getLivenessHTML, type LivenessConfig } from "../utils/htmlTemplate";
import { startLocalServer, stopLocalServer } from "../utils/localServer";
```

---

## Step 3: Configure Permissions

### 3.1 Update app.json

Add permissions to your existing `app.json` file:

#### Android Permissions

Add to the `android.permissions` array:

```json
{
  "expo": {
    "android": {
      "permissions": [
        // ... your existing permissions ...
        "CAMERA",
        "RECORD_AUDIO",
        "INTERNET"
      ]
    }
  }
}
```

**Note:** If you already have these permissions, you don't need to add them again.

#### iOS Permissions

Add to the `ios.infoPlist` object:

```json
{
  "expo": {
    "ios": {
      "infoPlist": {
        // ... your existing infoPlist entries ...
        "NSCameraUsageDescription": "We need access to your camera for face verification",
        "NSMicrophoneUsageDescription": "We need access to your microphone for face verification"
      }
    }
  }
}
```

#### Expo Camera Plugin

Add to the `plugins` array:

```json
{
  "expo": {
    "plugins": [
      // ... your existing plugins ...
      [
        "expo-camera",
        {
          "cameraPermission": "Allow $(PRODUCT_NAME) to access your camera for face verification",
          "microphonePermission": "Allow $(PRODUCT_NAME) to access your microphone for face verification"
        }
      ]
    ]
  }
}
```

**Complete Example:**

```json
{
  "expo": {
    "name": "YourApp",
    "slug": "your-app",
    "version": "1.0.0",
    "ios": {
      "infoPlist": {
        "NSCameraUsageDescription": "We need access to your camera for face verification",
        "NSMicrophoneUsageDescription": "We need access to your microphone for face verification"
      }
    },
    "android": {
      "permissions": ["CAMERA", "RECORD_AUDIO", "INTERNET"]
    },
    "plugins": [
      [
        "expo-camera",
        {
          "cameraPermission": "Allow $(PRODUCT_NAME) to access your camera for face verification",
          "microphonePermission": "Allow $(PRODUCT_NAME) to access your microphone for face verification"
        }
      ]
    ]
  }
}
```

---

## Step 4: Regenerate Native Code

### 4.1 Important: Development Build Required

⚠️ **Critical:** `expo-http-server` is a native module. You **cannot** use Expo Go. You must create a development build.

### 4.2 Regenerate Native Code

After updating `app.json`, regenerate the native code:

```bash
npx expo prebuild --clean
```

This command will:

- Generate/update `android/` and `ios/` folders
- Link native modules (including `expo-http-server`)
- Configure permissions in native code
- Set up Expo modules

**Note:** The `--clean` flag removes existing native folders first. If you have custom native code, make sure it's backed up or in version control.

### 4.3 Create local.properties (Android)

After `prebuild`, create `android/local.properties` with your Android SDK path:

**Windows:**

```bash
echo "sdk.dir=C:\\Users\\YOUR_USERNAME\\AppData\\Local\\Android\\Sdk" > android/local.properties
```

**macOS:**

```bash
echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties
```

**Linux:**

```bash
echo "sdk.dir=$HOME/Android/Sdk" > android/local.properties
```

**To find your Android SDK path:**

- Open Android Studio
- Go to Settings → Appearance & Behavior → System Settings → Android SDK
- The path is shown at the top

**Important:** This file is deleted by `prebuild --clean`, so you'll need to recreate it after each clean.

---

## Step 5: Integrate with Navigation

Choose the integration method that fits your app:

### Option A: Standalone Screen

If you're using React Navigation, add a new screen:

**1. Add to your navigation file:**

```typescript
// In your navigation file (e.g., AppNavigator.tsx, Navigation.tsx)
import { LivenessScreen } from '../screens/LivenessScreen';

// Add to your stack navigator
<Stack.Screen
  name="Liveness"
  component={LivenessScreen}
  options={{ title: 'Face Verification' }}
/>
```

**2. Navigate to it:**

```typescript
// From any screen
navigation.navigate("Liveness");
```

### Option B: Embed in Existing Screen

Embed the WebView directly in an existing screen:

```typescript
import React, { useState } from 'react';
import { View, Button } from 'react-native';
import { LivenessWebView } from '../components/LivenessWebView';

const MyExistingScreen = () => {
  const [showLiveness, setShowLiveness] = useState(false);

  return (
    <View>
      {showLiveness ? (
        <LivenessWebView
          config={{
            apiBaseUrl: "https://your-api-url.com",
            token: "your-api-token",
            endpoints: {
              createSession: "/ext-verification?appCode={yourAppCode}&email={email}",
              verify: "/ext-verification/{sessionId}?appCode={yourAppCode}&email={email}"
            }
          }}
          onComplete={(data) => {
            setShowLiveness(false);
            // Handle success - navigate, update state, etc.
            console.log('Liveness completed:', data);
          }}
          onError={(error) => {
            setShowLiveness(false);
            // Handle error
            console.error('Liveness error:', error);
          }}
          onClose={() => setShowLiveness(false)}
        />
      ) : (
        <Button
          title="Start Liveness Check"
          onPress={() => setShowLiveness(true)}
        />
      )}
    </View>
  );
};
```

### Option C: Modal/Overlay

Use a modal for a full-screen experience:

```typescript
import React, { useState } from 'react';
import { Modal, View, Button } from 'react-native';
import { LivenessWebView } from '../components/LivenessWebView';

const MyScreen = () => {
  const [showLiveness, setShowLiveness] = useState(false);

  return (
    <View>
      <Button
        title="Verify Identity"
        onPress={() => setShowLiveness(true)}
      />

      <Modal
        visible={showLiveness}
        animationType="slide"
        presentationStyle="fullScreen"
        onRequestClose={() => setShowLiveness(false)}
      >
        <LivenessWebView
          config={{
            apiBaseUrl: "https://your-api-url.com",
            token: "your-api-token",
            endpoints: {
              createSession: "/ext-verification?appCode={yourAppCode}&email={email}",
              verify: "/ext-verification/{sessionId}?appCode={yourAppCode}&email={email}"
            }
          }}
          onComplete={(data) => {
            setShowLiveness(false);
            // Handle success
          }}
          onError={(error) => {
            setShowLiveness(false);
            // Handle error
          }}
          onClose={() => setShowLiveness(false)}
        />
      </Modal>
    </View>
  );
};
```

---

## Step 6: Connect to Your API/Auth

### 6.1 Get API Token from Your Auth System

Instead of hardcoding the token, integrate with your existing authentication:

```typescript
import { useAuth } from '../hooks/useAuth'; // Your existing auth hook
import { LivenessWebView } from '../components/LivenessWebView';

const MyScreen = () => {
  const { token, apiBaseUrl } = useAuth(); // Your existing auth

  const config = {
    apiBaseUrl: apiBaseUrl || 'https://your-api-url.com',
    token: token, // Use your existing token
    endpoints: {
      createSession: "/ext-verification?appCode={yourAppCode}&email={email}",
              verify: "/ext-verification/{sessionId}?appCode={yourAppCode}&email={email}",
    },
  };

  return (
    <LivenessWebView
      config={config}
      onComplete={(data) => {
        // Send result to your API
        fetch(`${apiBaseUrl}/api/verify-result`, {
          method: 'POST',
          headers: {
            'Authorization': `Bearer ${token}`,
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(data),
        })
        .then(response => response.json())
        .then(result => {
          // Handle API response
          console.log('Verification result:', result);
        });
      }}
      onError={(error) => {
        // Handle error
        console.error('Liveness error:', error);
      }}
    />
  );
};
```

### 6.2 Handle Token Refresh

If your app has token refresh logic:

```typescript
import { useAuth } from '../hooks/useAuth';

const MyScreen = () => {
  const { token, refreshToken, isTokenValid } = useAuth();
  const [showLiveness, setShowLiveness] = useState(false);

  const handleStartLiveness = async () => {
    // Ensure token is valid before starting
    if (!isTokenValid()) {
      await refreshToken();
    }
    setShowLiveness(true);
  };

  return (
    <View>
      <Button title="Start Verification" onPress={handleStartLiveness} />
      {showLiveness && (
        <LivenessWebView
          config={{
            apiBaseUrl: apiBaseUrl,
            token: token,
            endpoints: { /* ... */ }
          }}
          onComplete={(data) => {
            setShowLiveness(false);
            // Handle success
          }}
        />
      )}
    </View>
  );
};
```

### 6.3 Use Your API Configuration

If you have a centralized API config:

```typescript
import { API_CONFIG } from "../config/api"; // Your existing config
import { getAuthToken } from "../utils/auth"; // Your existing auth utility

const config = {
  apiBaseUrl: API_CONFIG.baseURL,
  token: await getAuthToken(), // Your existing token getter
  endpoints: {
    createSession: API_CONFIG.endpoints.liveness.create,
    verify: API_CONFIG.endpoints.liveness.verify,
  },
};
```

---

## Step 7: Build and Test

### 7.1 Build Development Build

Since `expo-http-server` requires native code, you must build a development build:

**For Android:**

```bash
npx expo run:android
```

**For iOS:**

```bash
npx expo run:ios
```

**Note:** This will compile native code and install the app on your device/emulator.

### 7.2 Start Development Server

After building, start the development server:

```bash
npx expo start --dev-client
```

**Important:** Use `--dev-client` flag, not regular Expo Go.

### 7.3 Test the Implementation

1. Navigate to the screen with the liveness check
2. Tap the button to start liveness
3. Grant camera/microphone permissions when prompted
4. Complete the liveness check flow
5. Verify the `onComplete` callback receives the data

---

## Important Considerations

### 1. Development Build Required

- ❌ **Cannot use Expo Go** - `expo-http-server` is a native module
- ✅ **Must create development build** - Use `npx expo run:android` or `npx expo run:ios`
- ✅ **Use `--dev-client` flag** when starting Expo

### 2. Order of Operations Matters

**Correct Order:**

1. Install dependencies
2. Add files
3. Update `app.json`
4. Regenerate native code (`prebuild`)
5. Create `local.properties`
6. Build app
7. Test

**Wrong Order:**

- Regenerating native code before installing dependencies
- Building without regenerating native code
- Forgetting to create `local.properties`

### 3. Windows Path Length

If you're on Windows:

- Keep project path short (avoid deep nesting)
- Recommended: `C:\RN\YourApp\` or `C:\Projects\YourApp\`
- Windows has a 260-character path limit

### 4. Version Synchronization

Keep SDK versions in sync:

- `package.json`: `"@finclusionaibuild/liveness-sdk": "^1.0.3"`
- `bundleLoader.ts`: `@1.0.3` in CDN URL
- `htmlTemplate.ts`: `@1.0.3` in CDN URLs

When updating, update all three places.

### 5. Network Required

- SDK loads from CDN (unpkg.com)
- Requires internet connection
- Consider offline alternatives if needed

### 6. Native Code Regeneration

Run `npx expo prebuild --clean` after:

- Installing new native modules
- Updating `app.json` permissions/plugins
- Moving project location

### 7. local.properties Recreation

The `android/local.properties` file is deleted by `prebuild --clean`. Recreate it after each clean:

```bash
echo "sdk.dir=C:\\Users\\YOUR_USERNAME\\AppData\\Local\\Android\\Sdk" > android/local.properties
```

---

## Troubleshooting

### Issue: "Cannot find native module 'ExpoHttpServer'"

**Cause:** Using Expo Go or native code not regenerated.

**Solution:**

1. Ensure you're using a development build (not Expo Go)
2. Run `npx expo prebuild --clean`
3. Rebuild: `npx expo run:android` or `npx expo run:ios`

### Issue: "SDK location not found"

**Cause:** `android/local.properties` is missing.

**Solution:**

1. Create `android/local.properties` with your SDK path
2. Recreate after each `prebuild --clean`

### Issue: "Path too long" (Windows)

**Cause:** Project path exceeds Windows 260-character limit.

**Solution:**

1. Move project to shorter path: `C:\RN\YourApp\`
2. Or enable Windows long path support (requires admin)

### Issue: "No matching variant" for native modules

**Cause:** Dependencies not installed or native code not regenerated.

**Solution:**

1. Reinstall: `npm install --legacy-peer-deps`
2. Regenerate: `npx expo prebuild --clean`
3. Rebuild: `npx expo run:android`

### Issue: Camera permissions not working

**Cause:** Permissions not configured in `app.json`.

**Solution:**

1. Verify permissions in `app.json` (Android and iOS)
2. Add `expo-camera` plugin to `app.json`
3. Regenerate: `npx expo prebuild --clean`
4. Rebuild app

### Issue: SDK not loading in WebView

**Cause:** Network issue or CDN URL incorrect.

**Solution:**

1. Check internet connection
2. Verify CDN URLs in `bundleLoader.ts` and `htmlTemplate.ts`
3. Check browser console in WebView for errors
4. Verify SDK version matches in all files

---

## Quick Checklist

Use this checklist to ensure you've completed all steps:

- [ ] **Dependencies Installed**
  - [ ] `@finclusionaibuild/liveness-sdk`
  - [ ] `expo-http-server`
  - [ ] `expo-camera`
  - [ ] `react-native-webview`
  - [ ] `@tanstack/react-query`

- [ ] **Files Added**
  - [ ] `src/utils/bundleLoader.ts`
  - [ ] `src/utils/localServer.ts`
  - [ ] `src/utils/htmlTemplate.ts`
  - [ ] `src/components/LivenessWebView.tsx`
  - [ ] (Optional) `src/screens/LivenessScreen.tsx`

- [ ] **Version Numbers Updated**
  - [ ] SDK version in `bundleLoader.ts`
  - [ ] SDK version in `htmlTemplate.ts`
  - [ ] React Query version (if different)

- [ ] **Permissions Configured**
  - [ ] Android permissions in `app.json`
  - [ ] iOS permissions in `app.json`
  - [ ] `expo-camera` plugin added

- [ ] **Native Code Generated**
  - [ ] Ran `npx expo prebuild --clean`
  - [ ] Created `android/local.properties`

- [ ] **Integration Complete**
  - [ ] Integrated with navigation
  - [ ] Connected to API/auth system
  - [ ] Updated import paths (if needed)

- [ ] **Build and Test**
  - [ ] Built development build
  - [ ] Started dev server with `--dev-client`
  - [ ] Tested on device/emulator
  - [ ] Verified permissions work
  - [ ] Verified SDK loads and works

---

## Next Steps

After successful implementation:

1. **Customize UI/UX** - Adjust styling to match your app
2. **Add Error Handling** - Implement retry logic and better error messages
3. **Add Analytics** - Track liveness check events
4. **Optimize Performance** - Monitor and optimize if needed
5. **Test on Multiple Devices** - Ensure compatibility across devices
6. **Handle Edge Cases** - Network failures, permission denials, etc.

---

## Additional Resources

- **Implementation Files:** See `IMPLEMENTATION_FILES.md` for all file contents
- **SDK Documentation:** Check the SDK's README for API details
- **Expo Documentation:** [expo.dev/docs](https://docs.expo.dev) for Expo-specific help

---

## Support

If you encounter issues:

1. Check the [Troubleshooting](#troubleshooting) section
2. Verify all steps in the [Quick Checklist](#quick-checklist)
3. Check Expo and React Native documentation
4. Review error messages in console/logs

---

**Last Updated:** Based on SDK version 1.0.3 and Expo SDK 54
