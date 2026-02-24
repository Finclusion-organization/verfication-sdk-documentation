# @finclusion/liveness-sdk

A comprehensive Face Liveness Detection SDK for React applications. This SDK provides biometric face verification capabilities with a mobile-responsive UI.

## Features

- ✅ **Face Liveness Detection** - Real-time face verification.
- ✅ **Mobile Responsive** - Optimized for mobile, tablet, and desktop devices
- ✅ **Multiple Components** - `LivenessDetector`, `ExternalLiveness`, `PaymentLiveness`
- ✅ **TypeScript Support** - Full TypeScript definitions included
- ✅ **Error Handling** - Comprehensive error handling and retry mechanisms
- ✅ **Customizable** - Custom logos, instruction text, and styling
- ✅ **React Native Ready** - Works with React Native via WebView

## Installation

```bash
npm install @finclusionaibuild/liveness-sdk
```

## Peer Dependencies

The SDK requires these peer dependencies to be installed in your project:

```bash
npm install react@^18.0.0 react-dom@^18.0.0 @tanstack/react-query@^5.39.0
```

## Prerequisites

1. **React Query Setup**: You must wrap your application (or the component using the SDK) with `QueryClientProvider`:

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      {/* Your app */}
    </QueryClientProvider>
  );
}
```

2. **CSS Import**: You must import the SDK's stylesheet:

```tsx
import "@finclusionaibuild/liveness-sdk/styles.css";
```

## Quick Start (Web)

### Basic Example

```tsx
import React from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { LivenessDetector } from "@finclusionaibuild/liveness-sdk";
import "@finclusionaibuild/liveness-sdk/styles.css";

const queryClient = new QueryClient();

function App() {
  const config = {
    apiBaseUrl: "https://api.example.com",
    getAuthToken: () => localStorage.getItem("authToken"),
    endpoints: {
      createSession: "/ext-verification?appCode={yourAppCode}&email={email}",
      verify:
        "/ext-verification/{sessionId}?appCode={yourAppCode}&email={email}",
    },
  };

  const handleComplete = () => {
    console.log("Liveness check completed!");
    // Navigate to next step
  };

  return (
    <QueryClientProvider client={queryClient}>
      <LivenessDetector
        config={config}
        token={localStorage.getItem("authToken")}
        gotoNext={handleComplete}
      />
    </QueryClientProvider>
  );
}
```

### Advanced Example with Customization

```tsx
import React, { useState } from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import {
  LivenessDetector,
  type LivenessConfig,
} from "@finclusionaibuild/liveness-sdk";
import "@finclusionaibuild/liveness-sdk/styles.css";

const queryClient = new QueryClient();

function AdvancedLivenessExample() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const config: LivenessConfig = {
    apiBaseUrl: process.env.REACT_APP_API_BASE_URL || "https://api.example.com",
    getAuthToken: () => {
      // Get token from your auth system
      return localStorage.getItem("authToken");
    },
    endpoints: {
      createSession: "/api/v1/liveliness/create",
      verify: "/api/v1/liveliness/{sessionId}/verify",
    },
  };

  const handleComplete = async () => {
    setIsLoading(true);
    try {
      // Handle successful liveness check
      console.log("Liveness verification successful!");
      // Proceed to next step in your flow
      window.location.href = "/next-step";
    } catch (err) {
      setError("Failed to process liveness result");
      console.error(err);
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <QueryClientProvider client={queryClient}>
      <div className="container mx-auto p-4">
        {error && (
          <div className="mb-4 p-4 bg-red-100 border border-red-400 text-red-700 rounded">
            {error}
          </div>
        )}

        <LivenessDetector
          config={config}
          token={localStorage.getItem("authToken")}
          gotoNext={handleComplete}
          logoUrl="/custom-logo.svg" // Optional: Custom logo
          instructionText="Please position your face in the center of the frame and follow the instructions."
        />
      </div>
    </QueryClientProvider>
  );
}
```

### Error Handling Example

```tsx
import React, { useState } from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { LivenessDetector, type LivenessError } from "@finclusion/liveness-sdk";
import "@finclusionaibuild/liveness-sdk/styles.css";

const queryClient = new QueryClient();

function ErrorHandlingExample() {
  const [error, setError] = useState<LivenessError | null>(null);
  const [retryCount, setRetryCount] = useState(0);

  const config = {
    apiBaseUrl: "https://api.example.com",
    getAuthToken: () => localStorage.getItem("authToken"),
    endpoints: {
      createSession: "/ext-verification?appCode={yourAppCode}&email={email}",
      verify:
        "/ext-verification/{sessionId}?appCode={yourAppCode}&email={email}",
    },
  };

  const handleComplete = () => {
    console.log("Success!");
    setError(null);
    setRetryCount(0);
  };

  const handleError = (err: LivenessError) => {
    setError(err);
    console.error("Liveness error:", err);

    // Handle specific error types
    if (err.response?.status === 403) {
      // Handle unauthorized
      alert("Session expired. Please login again.");
    } else if (err.response?.status === 400) {
      // Handle bad request
      if (retryCount < 3) {
        setRetryCount((prev) => prev + 1);
        // Component will retry automatically
      } else {
        alert("Maximum retry attempts reached. Please contact support.");
      }
    }
  };

  return (
    <QueryClientProvider client={queryClient}>
      <div>
        {error && (
          <div className="mb-4 p-4 bg-yellow-100 border border-yellow-400 rounded">
            <p className="font-semibold">Error occurred:</p>
            <p>{error.message || "Unknown error"}</p>
            <p className="text-sm mt-2">Retry count: {retryCount}/3</p>
          </div>
        )}

        <LivenessDetector
          config={config}
          token={localStorage.getItem("authToken")}
          gotoNext={handleComplete}
        />
      </div>
    </QueryClientProvider>
  );
}
```

## Component API

### LivenessDetector

Main liveness detection component with full verification flow.

**Props:**

```typescript
interface LivenessDetectorProps {
  config: LivenessConfig; // Required: Configuration object
  token?: string | null; // Optional: Authentication token
  gotoNext: () => void; // Required: Callback on success
  logoUrl?: string; // Optional: Custom logo URL (defaults to iDCERTIFY logo)
  instructionText?: string; // Optional: Custom instruction text
}
```

**Example:**

```tsx
<LivenessDetector
  config={config}
  token={authToken}
  gotoNext={() => console.log("Complete!")}
  logoUrl="/my-logo.svg"
  instructionText="Custom instructions here"
/>
```

### ExternalLiveness

Standalone liveness component for external pages or separate flows.

**Props:**

```typescript
interface ExternalLivenessProps {
  config: LivenessConfig;
  token?: string | null;
  gotoNext: () => void;
  region?: string; // Optional:
  logoUrl?: string;
  instructionText?: string;
}
```

**Example:**

```tsx
<ExternalLiveness
  config={config}
  token={authToken}
  gotoNext={handleComplete}
  region="us-west-2"
/>
```

### PaymentLiveness

Payment verification variant that compares face with user profile.

**Props:**

```typescript
interface PaymentLivenessProps {
  config: LivenessConfig;
  token?: string | null;
  gotoNext: () => void;
  handleClose?: () => void; // Optional: Close handler
  logoUrl?: string;
  instructionText?: string;
  onSendOtp?: () => Promise<void>; // Optional: OTP sending callback
}
```

**Example:**

```tsx
<PaymentLiveness
  config={config}
  token={authToken}
  gotoNext={handleComplete}
  handleClose={() => setShowModal(false)}
  onSendOtp={async () => {
    await sendOtpToUser();
  }}
/>
```

## Configuration

### LivenessConfig

```typescript
interface LivenessConfig {
  apiBaseUrl: string; // Base URL for your API
  getAuthToken: () => string | null; // Function to get auth token
  includeLivenessGuide?: boolean; // Optional: Show guide modal
  endpoints?: {
    createSession?: string; // Optional: Custom endpoint (default: '/api/liveliness')
    verify?: string; // Optional: Custom verify endpoint
    compareWithUser?: string; // Optional: Custom compare endpoint (PaymentLiveness)
  };
}
```

**Example:**

```tsx
const config: LivenessConfig = {
  apiBaseUrl: "https://api.example.com",
  getAuthToken: () => {
    // Your token retrieval logic
    return localStorage.getItem("token");
  },
  includeLivenessGuide: true, // Show pre-liveness guide modal
  endpoints: {
    createSession: "/custom/liveliness/create",
    verify: "/custom/liveliness/{sessionId}/verify",
  },
};
```

## React Native Usage (WebView)

see [ReactNative_IMPLEMENTATION_GUIDE.md](https://github.com/Finclusion-organization/verfication-sdk-documentation/blob/main/ReactNative_IMPLEMENTATION_GUIDE.md)\
