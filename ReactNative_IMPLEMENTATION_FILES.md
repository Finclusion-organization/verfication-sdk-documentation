# Implementation Files for Finclusion Liveness SDK

This document contains all the required files needed to implement the `@finclusionaibuild/liveness-sdk` in a React Native/Expo app. Simply copy and paste each file's content into the corresponding file in your project.

## File Structure

```
YourProject/
├── src/
│   ├── components/
│   │   └── LivenessWebView.tsx
│   ├── screens/
│   │   └── LivenessScreen.tsx (optional - example screen)
│   └── utils/
│       ├── bundleLoader.ts
│       ├── localServer.ts
│       └── htmlTemplate.ts
```

---

## 1. src/utils/bundleLoader.ts

**Location:** `src/utils/bundleLoader.ts`

**Description:** Provides CDN URLs for the SDK bundle and CSS.

```typescript
/**
 * Utility to load React Native SDK bundle
 *
 * This file provides CDN URLs for the SDK bundle and CSS.
 */

/**
 * Get SDK bundle URL - using installed package version from CDN
 */
export const getSDKBundleURL = (): string => {
  // This URL should match the version specified in package.json
  // Update the version number to match your installed SDK version
  return "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/index.esm.js";
};

/**
 * Get SDK CSS URL
 */
export const getSDKCSSURL = (): string => {
  // This URL should match the version specified in package.json
  // Update the version number to match your installed SDK version
  return "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/styles.css";
};

/**
 * Get SDK bundle content (empty for CDN approach)
 * This is kept for compatibility with localServer.ts
 */
export const getRNBundleContent = (): string => {
  return "";
};

/**
 * Get SDK CSS content (empty for CDN approach)
 * This is kept for compatibility with htmlTemplate.ts
 */
export const getSDKCSSContent = (): string => {
  return "";
};
```

**Note:** Update the version number (`1.0.3`) to match the version you have installed in `package.json`.

---

## 2. src/utils/localServer.ts

**Location:** `src/utils/localServer.ts`

**Description:** Sets up a local HTTP server using `expo-http-server` to serve HTML content to the WebView.

```typescript
/**
 * HTTP Server for serving HTML content to WebView
 * Android WebView requires HTTPS/localhost for getUserMedia to work
 *
 * SOLUTION: Use expo-http-server to serve HTML over HTTP
 */

import * as HttpServer from "expo-http-server";
import { Platform } from "react-native";

let serverStarted = false;
let serverPort = 8765;

/**
 * Start HTTP server and serve HTML content
 * Returns the http://localhost URL that can be loaded by WebView
 */
export async function startLocalServer(htmlContent: string): Promise<string> {
  try {
    // Setup HTTP server if not already started
    if (!serverStarted) {
      HttpServer.setup(serverPort, (event: any) => {
        if (event.status === "ERROR") {
          console.error("❌ HTTP server error:", event);
        } else {
          console.log("✅ HTTP server status:", event.status);
        }
      });

      // Route to serve HTML content
      HttpServer.route("/liveness.html", "GET", async (request: any) => {
        console.log("📥 HTTP request received for /liveness.html");
        return {
          statusCode: 200,
          contentType: "text/html; charset=utf-8",
          headers: {
            "Access-Control-Allow-Origin": "*",
            "Cache-Control": "no-cache",
          },
          body: htmlContent,
        };
      });

      // Start the server
      HttpServer.start();
      serverStarted = true;
      console.log(`✅ HTTP server started on port ${serverPort}`);
    } else {
      // Server already running, update the route
      HttpServer.route("/liveness.html", "GET", async (request: any) => {
        console.log("📥 HTTP request received for /liveness.html");
        return {
          statusCode: 200,
          contentType: "text/html; charset=utf-8",
          headers: {
            "Access-Control-Allow-Origin": "*",
            "Cache-Control": "no-cache",
          },
          body: htmlContent,
        };
      });
    }

    // Return HTTP URL
    const httpUrl = `http://localhost:${serverPort}/liveness.html`;
    console.log("🌐 Serving HTML at:", httpUrl);
    return httpUrl;
  } catch (error) {
    console.error("❌ Failed to start HTTP server:", error);
    throw error;
  }
}

/**
 * Get SDK bundle URL (HTTP server)
 * Returns empty string for CDN approach
 */
export function getSDKBundleURL(): string {
  // For CDN approach, return empty string
  // The HTML template will load from CDN directly
  return "";
}

/**
 * Stop the HTTP server
 */
export function stopLocalServer() {
  if (serverStarted) {
    try {
      HttpServer.stop();
      serverStarted = false;
      console.log("🛑 HTTP server stopped");
    } catch (error) {
      console.error("Failed to stop HTTP server:", error);
    }
  }
}
```

---

## 3. src/utils/htmlTemplate.ts

**Location:** `src/utils/htmlTemplate.ts`

**Description:** Generates the HTML content for the WebView. This is a large file (~1000 lines) that includes polyfills, permission handling, and SDK initialization.

**⚠️ IMPORTANT:** This file is very large. Make sure to copy the entire content.

```typescript
/**
 * HTML Template for embedding @finclusion/liveness-sdk in WebView
 *
 * This template loads React, ReactDOM, React Query, and the SDK from CDN
 */

import { getSDKBundleURL, getSDKCSSURL } from "./bundleLoader";

export interface LivenessConfig {
  apiBaseUrl: string;
  token: string;
  endpoints?: {
    createSession?: string;
    verify?: string;
  };
}

export const getLivenessHTML = (config: LivenessConfig): string => {
  const { apiBaseUrl, token, endpoints } = config;

  // Get SDK URLs (using installed package version via CDN)
  const sdkBundleURL =
    "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/index.esm.js";
  const sdkCSSURL =
    "https://unpkg.com/@finclusionaibuild/liveness-sdk@1.0.3/dist/styles.css";

  return `
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <meta http-equiv="Content-Security-Policy" content="default-src * 'unsafe-inline' 'unsafe-eval'; script-src * 'unsafe-inline' 'unsafe-eval'; connect-src * 'unsafe-inline'; img-src * data: blob: 'unsafe-inline'; frame-src *; style-src * 'unsafe-inline'; media-src * 'unsafe-inline';">
  <title>Liveness Check</title>
  
  <!-- SDK CSS (from CDN) -->
  <link rel="stylesheet" href="${sdkCSSURL}">
  
  <!-- Basic styles -->
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;
      overflow: hidden;
      background-color: #ffffff;
    }
    #root {
      width: 100vw;
      height: 100vh;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
    }
    .error-container {
      padding: 20px;
      text-align: center;
      color: #e74c3c;
    }
    .loading-container {
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      flex-direction: column;
      gap: 16px;
    }
    .spinner {
      width: 40px;
      height: 40px;
      border: 4px solid #f3f3f3;
      border-top: 4px solid #3498db;
      border-radius: 50%;
      animation: spin 1s linear infinite;
    }
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
  </style>
  
  <!-- Immediate test to verify JavaScript is executing -->
  <script>
    console.log('🔴 IMMEDIATE TEST: JavaScript executing');
    if (window.ReactNativeWebView) {
      window.ReactNativeWebView.postMessage(JSON.stringify({
        type: 'WEBVIEW_LOG',
        message: '🔴 IMMEDIATE TEST: JavaScript executing'
      }));
    }
  </script>

  <!-- Polyfills for localStorage, sessionStorage, process -->
  <script>
    (function() {
      'use strict';
      var storage = {};
      
      try {
        window.localStorage = window.localStorage || {};
      } catch (e) {
        try {
          Object.defineProperty(window, 'localStorage', {
            value: {},
            writable: true,
            configurable: true
          });
        } catch (e2) {
          window['localStorage'] = {};
        }
      }
      
      function safeGetItem(key) {
        try {
          return storage[key] || null;
        } catch (e) {
          return null;
        }
      }
      
      function safeSetItem(key, value) {
        try {
          storage[key] = String(value);
        } catch (e) {}
      }
      
      function safeRemoveItem(key) {
        try {
          delete storage[key];
        } catch (e) {}
      }
      
      function safeClear() {
        try {
          storage = {};
        } catch (e) {}
      }
      
      var localStorageObj = {
        getItem: safeGetItem,
        setItem: safeSetItem,
        removeItem: safeRemoveItem,
        clear: safeClear,
        get length() {
          try {
            return Object.keys(storage).length;
          } catch (e) {
            return 0;
          }
        },
        key: function(index) {
          try {
            var keys = Object.keys(storage);
            return keys[index] || null;
          } catch (e) {
            return null;
          }
        }
      };
      
      try {
        if (typeof window.localStorage !== 'undefined' && window.localStorage !== null) {
          try {
            window.localStorage.setItem('_polyfill_test', 'test');
            window.localStorage.removeItem('_polyfill_test');
            var nativeLocalStorage = window.localStorage;
            window.localStorage = {
              getItem: function(key) {
                try {
                  return nativeLocalStorage.getItem(key);
                } catch (e) {
                  return safeGetItem(key);
                }
              },
              setItem: function(key, value) {
                try {
                  nativeLocalStorage.setItem(key, value);
                } catch (e) {
                  safeSetItem(key, value);
                }
              },
              removeItem: function(key) {
                try {
                  nativeLocalStorage.removeItem(key);
                } catch (e) {
                  safeRemoveItem(key);
                }
              },
              clear: function() {
                try {
                  nativeLocalStorage.clear();
                } catch (e) {
                  safeClear();
                }
              },
              get length() {
                try {
                  return nativeLocalStorage.length;
                } catch (e) {
                  return localStorageObj.length;
                }
              },
              key: function(index) {
                try {
                  return nativeLocalStorage.key(index);
                } catch (e) {
                  return localStorageObj.key(index);
                }
              }
            };
          } catch (e) {
            window.localStorage = localStorageObj;
          }
        } else {
          window.localStorage = localStorageObj;
        }
      } catch (e) {
        window.localStorage = localStorageObj;
      }
      
      if (!window.localStorage) {
        window.localStorage = localStorageObj;
      }
    })();
  </script>
  
  <!-- sessionStorage Polyfill -->
  <script>
    (function() {
      'use strict';
      var sessionStorage = {};
      
      try {
        window.sessionStorage = window.sessionStorage || {};
      } catch (e) {
        try {
          Object.defineProperty(window, 'sessionStorage', {
            value: {},
            writable: true,
            configurable: true
          });
        } catch (e2) {
          window['sessionStorage'] = {};
        }
      }
      
      function safeSessionGetItem(key) {
        try {
          return sessionStorage[key] || null;
        } catch (e) {
          return null;
        }
      }
      
      function safeSessionSetItem(key, value) {
        try {
          sessionStorage[key] = String(value);
        } catch (e) {}
      }
      
      function safeSessionRemoveItem(key) {
        try {
          delete sessionStorage[key];
        } catch (e) {}
      }
      
      function safeSessionClear() {
        try {
          sessionStorage = {};
        } catch (e) {}
      }
      
      var sessionStorageObj = {
        getItem: safeSessionGetItem,
        setItem: safeSessionSetItem,
        removeItem: safeSessionRemoveItem,
        clear: safeSessionClear,
        get length() {
          try {
            return Object.keys(sessionStorage).length;
          } catch (e) {
            return 0;
          }
        },
        key: function(index) {
          try {
            var keys = Object.keys(sessionStorage);
            return keys[index] || null;
          } catch (e) {
            return null;
          }
        }
      };
      
      try {
        if (typeof window.sessionStorage !== 'undefined' && window.sessionStorage !== null) {
          try {
            window.sessionStorage.setItem('_polyfill_test', 'test');
            window.sessionStorage.removeItem('_polyfill_test');
            var nativeSessionStorage = window.sessionStorage;
            window.sessionStorage = {
              getItem: function(key) {
                try {
                  return nativeSessionStorage.getItem(key);
                } catch (e) {
                  return safeSessionGetItem(key);
                }
              },
              setItem: function(key, value) {
                try {
                  nativeSessionStorage.setItem(key, value);
                } catch (e) {
                  safeSessionSetItem(key, value);
                }
              },
              removeItem: function(key) {
                try {
                  nativeSessionStorage.removeItem(key);
                } catch (e) {
                  safeSessionRemoveItem(key);
                }
              },
              clear: function() {
                try {
                  nativeSessionStorage.clear();
                } catch (e) {
                  safeSessionClear();
                }
              },
              get length() {
                try {
                  return nativeSessionStorage.length;
                } catch (e) {
                  return sessionStorageObj.length;
                }
              },
              key: function(index) {
                try {
                  return nativeSessionStorage.key(index);
                } catch (e) {
                  return sessionStorageObj.key(index);
                }
              }
            };
          } catch (e) {
            window.sessionStorage = sessionStorageObj;
          }
        } else {
          window.sessionStorage = sessionStorageObj;
        }
      } catch (e) {
        window.sessionStorage = sessionStorageObj;
      }
      
      if (!window.sessionStorage) {
        window.sessionStorage = sessionStorageObj;
      }
    })();
  </script>
  
  <!-- process polyfill -->
  <script>
    (function() {
      'use strict';
      if (typeof process === 'undefined') {
        window.process = {
          env: {
            NODE_ENV: 'production'
          },
          version: '',
          versions: {},
          platform: 'browser',
          browser: true
        };
        
        if (typeof global !== 'undefined') {
          global.process = window.process;
        }
        
        if (typeof self !== 'undefined' && self !== window) {
          self.process = window.process;
        }
      }
    })();
  </script>
  
  <!-- Error handler -->
  <script>
    (function() {
      'use strict';
      
      function sendLog(message, data) {
        var maxMessageLength = 500;
        var truncatedMessage = typeof message === 'string' && message.length > maxMessageLength
          ? message.substring(0, maxMessageLength) + '... (truncated)'
          : message;
        
        var logData = '';
        if (data) {
          try {
            var dataStr = JSON.stringify(data);
            if (dataStr.length > 1000) {
              logData = dataStr.substring(0, 1000) + '... (truncated)';
            } else {
              logData = dataStr;
            }
          } catch (e) {
            logData = '';
          }
        }
        
        if (window.ReactNativeWebView) {
          try {
            window.ReactNativeWebView.postMessage(JSON.stringify({
              type: 'WEBVIEW_LOG',
              message: truncatedMessage,
              data: logData
            }));
          } catch (e) {}
        }
      }
      
      function safeSerializeError(error) {
        if (!error) return null;
        const obj = {};
        for (const key in error) {
          if (typeof error[key] !== 'function') {
            obj[key] = error[key];
          }
        }
        obj.message = error.message;
        obj.name = error.name;
        obj.stack = error.stack;
        return obj;
      }
      
      window.addEventListener('error', function(event) {
        sendLog('ERROR: Uncaught error in WebView', {
          message: event.message,
          filename: event.filename,
          lineno: event.lineno,
          colno: event.colno,
          error: safeSerializeError(event.error)
        });
        
        if (window.ReactNativeWebView) {
          try {
            window.ReactNativeWebView.postMessage(JSON.stringify({
              type: 'WEBVIEW_ERROR',
              error: {
                message: event.message,
                filename: event.filename,
                lineno: event.lineno,
                colno: event.colno,
                error: safeSerializeError(event.error)
              }
            }));
          } catch (e) {}
        }
      });
      
      window.addEventListener('unhandledrejection', function(event) {
        sendLog('ERROR: Unhandled promise rejection in WebView', {
          reason: event.reason && event.reason.message ? event.reason.message : String(event.reason)
        });
        
        if (window.ReactNativeWebView) {
          try {
            var reasonMsg = event.reason && event.reason.message ? event.reason.message : 'Unknown';
            window.ReactNativeWebView.postMessage(JSON.stringify({
              type: 'WEBVIEW_ERROR',
              error: {
                message: 'Unhandled promise rejection: ' + reasonMsg.substring(0, 500),
                reason: event.reason && event.reason.message ? event.reason.message : String(event.reason)
              }
            }));
          } catch (e) {}
        }
      });
    })();
  </script>
  
  <!-- Request camera permissions early -->
  <script>
    (function() {
      'use strict';
      
      function sendLog(message, data) {
        var maxMessageLength = 500;
        var truncatedMessage = typeof message === 'string' && message.length > maxMessageLength
          ? message.substring(0, maxMessageLength) + '... (truncated)'
          : message;
        
        var logData = '';
        if (data) {
          try {
            var dataStr = JSON.stringify(data);
            if (dataStr.length > 1000) {
              logData = dataStr.substring(0, 1000) + '... (truncated)';
            } else {
              logData = dataStr;
            }
          } catch (e) {
            logData = '';
          }
        }
        
        if (window.ReactNativeWebView) {
          try {
            window.ReactNativeWebView.postMessage(JSON.stringify({
              type: 'WEBVIEW_LOG',
              message: truncatedMessage,
              data: logData
            }));
          } catch (e) {}
        }
      }
      
      // Ensure navigator.mediaDevices exists
      if (typeof navigator !== 'undefined') {
        if (!navigator.mediaDevices) {
          navigator.mediaDevices = {};
        }
        
        // Polyfill getUserMedia if not available
        if (!navigator.mediaDevices.getUserMedia) {
          if (navigator.getUserMedia) {
            navigator.mediaDevices.getUserMedia = function(constraints) {
              return new Promise(function(resolve, reject) {
                navigator.getUserMedia(constraints, resolve, reject);
              });
            };
          } else if (navigator.webkitGetUserMedia) {
            navigator.mediaDevices.getUserMedia = function(constraints) {
              return new Promise(function(resolve, reject) {
                navigator.webkitGetUserMedia(constraints, resolve, reject);
              });
            };
          } else if (navigator.mozGetUserMedia) {
            navigator.mediaDevices.getUserMedia = function(constraints) {
              return new Promise(function(resolve, reject) {
                navigator.mozGetUserMedia(constraints, resolve, reject);
              });
            };
          } else {
            sendLog('⚠️ getUserMedia polyfill not available - WebView may not support camera');
          }
        }
      }
      
      // Wait a bit for WebView to be fully ready
      setTimeout(function() {
        // Check if getUserMedia is available (after polyfill)
        if (navigator && navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
          sendLog('✅ getUserMedia is available, requesting permissions...');
          navigator.mediaDevices.getUserMedia({ video: true, audio: false })
            .then(function(videoStream) {
              sendLog('Video permission granted');
              videoStream.getTracks().forEach(function(track) {
                track.stop();
              });
              
              navigator.mediaDevices.getUserMedia({ video: false, audio: true })
                .then(function(audioStream) {
                  sendLog('Audio permission granted');
                  audioStream.getTracks().forEach(function(track) {
                    track.stop();
                  });
                  if (window.ReactNativeWebView) {
                    try {
                      window.ReactNativeWebView.postMessage(JSON.stringify({
                        type: 'CAMERA_PERMISSIONS_GRANTED',
                        hasAudio: true
                      }));
                    } catch (e) {}
                  }
                })
                .catch(function(audioErr) {
                  sendLog('Audio permission request failed, proceeding with video only:', audioErr.name, audioErr.message);
                  if (window.ReactNativeWebView) {
                    try {
                      window.ReactNativeWebView.postMessage(JSON.stringify({
                        type: 'CAMERA_PERMISSIONS_GRANTED',
                        hasAudio: false,
                        audioError: {
                          name: audioErr.name,
                          message: audioErr.message
                        }
                      }));
                    } catch (e) {}
                  }
                });
            })
            .catch(function(videoErr) {
              sendLog('Video permission request failed:', videoErr.name, videoErr.message);
              if (window.ReactNativeWebView) {
                try {
                  window.ReactNativeWebView.postMessage(JSON.stringify({
                    type: 'CAMERA_PERMISSIONS_DENIED',
                    error: {
                      name: videoErr.name,
                      message: videoErr.message
                    }
                  }));
                } catch (e) {}
              }
            });
        } else {
          sendLog('❌ getUserMedia check failed', {
            hasNavigator: typeof navigator !== 'undefined',
            hasMediaDevices: navigator && typeof navigator.mediaDevices !== 'undefined',
            hasGetUserMedia: navigator && navigator.mediaDevices && typeof navigator.mediaDevices.getUserMedia !== 'undefined'
          });
          
          if (window.ReactNativeWebView) {
            try {
              window.ReactNativeWebView.postMessage(JSON.stringify({
                type: 'CAMERA_NOT_AVAILABLE',
                error: {
                  message: 'getUserMedia API not available in WebView. Make sure WebView is configured for media access.'
                }
              }));
            } catch (e) {}
          }
        }
      }, 1000); // Wait 1 second for WebView to be fully ready
    })();
  </script>
</head>
<body>
  <div id="root">
    <div class="loading-container">
      <div class="spinner"></div>
      <p>Loading Liveness SDK...</p>
    </div>
  </div>
  
  <!-- Load React, ReactDOM, and React Query from CDN -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@tanstack/react-query@5.39.0/dist/umd/index.production.min.js"></script>

  <!-- Load SDK from CDN -->
  <script src="${sdkBundleURL}"></script>
  
  <!-- Main Initialization script -->
  <script>
    (function() {
      'use strict';
      
      function sendLog(message, data) {
        var maxMessageLength = 500;
        var truncatedMessage = typeof message === 'string' && message.length > maxMessageLength
          ? message.substring(0, maxMessageLength) + '... (truncated)'
          : message;
        
        var logData = '';
        if (data) {
          try {
            var dataStr = JSON.stringify(data);
            if (dataStr.length > 1000) {
              logData = dataStr.substring(0, 1000) + '... (truncated)';
            } else {
              logData = dataStr;
            }
          } catch (e) {
            logData = '';
          }
        }
        
        if (window.ReactNativeWebView) {
          try {
            window.ReactNativeWebView.postMessage(JSON.stringify({
              type: 'WEBVIEW_LOG',
              message: truncatedMessage,
              data: logData
            }));
          } catch (e) {}
        }
      }
      
      function sendMessageToRN(type, data) {
        if (window.ReactNativeWebView) {
          try {
            window.ReactNativeWebView.postMessage(JSON.stringify({ type: type, ...data }));
          } catch (e) {}
        }
      }
      
      // Expose initApp globally so it can be called by the injected script
      window.initApp = function initApp() {
        sendLog('=== Initializing SDK ===');
        
        // Wait for SDK bundle to load and expose globals
        var checkAttempts = 0;
        var maxAttempts = 100; // Wait up to 10 seconds (100 * 100ms)
        
        function checkAndInit() {
          checkAttempts++;
          
          // Check if SDK bundle loaded (UMD exposes on window.FinclusionLivenessSDK)
          var SDK = window.FinclusionLivenessSDK;
          
          // React and ReactDOM should be exposed on window by CDN scripts
          var React = window.React;
          var ReactDOM = window.ReactDOM;
          var ReactQuery = window.TanStackReactQuery || window.ReactQuery;
          
          if (!SDK || !React || !ReactDOM || !ReactQuery) {
            if (checkAttempts >= maxAttempts) {
              // Timeout - log what we found
              sendLog('❌ Timeout waiting for bundle globals after ' + checkAttempts + ' attempts', {
                SDK: !!SDK,
                React: !!React,
                ReactDOM: !!ReactDOM,
                ReactQuery: !!ReactQuery,
                TanStackReactQuery: typeof window.TanStackReactQuery !== 'undefined',
                ReactQueryAlt: typeof window.ReactQuery !== 'undefined',
                allWindowKeys: Object.keys(window).filter(function(k) {
                  return k.includes('React') || k.includes('Query') || k.includes('Finclusion') || k.includes('Liveness') || k.includes('SDK');
                })
              });
              sendMessageToRN('SDK_ERROR', {
                error: { message: 'SDK bundle loaded but globals not exposed. Check bundle execution.' }
              });
              return;
            }
            
            if (checkAttempts % 10 === 0) {
              sendLog('⚠️ Waiting for globals... (Attempt ' + checkAttempts + '/' + maxAttempts + ')', {
                FinclusionLivenessSDK: !!SDK,
                React: !!React,
                ReactDOM: !!ReactDOM,
                TanStackReactQuery: !!ReactQuery
              });
            }
            setTimeout(checkAndInit, 100);
            return;
          }
          
          sendLog('✅ All globals now available');
          sendMessageToRN('SDK_LOADED', {});
          
          // Get LivenessDetector component from SDK
          var LivenessDetector = SDK.LivenessDetector;
          
          if (!LivenessDetector) {
            sendLog('ERROR: LivenessDetector not found in SDK');
            sendMessageToRN('SDK_ERROR', {
              error: { message: 'LivenessDetector component not found' }
            });
            return;
          }
          
          sendLog('LivenessDetector found');
          
          // Create QueryClient
          var QueryClient = ReactQuery.QueryClient;
          var QueryClientProvider = ReactQuery.QueryClientProvider;
          
          if (!QueryClient || !QueryClientProvider) {
            sendLog('ERROR: QueryClient or QueryClientProvider not found');
            sendMessageToRN('SDK_ERROR', {
              error: { message: 'React Query providers not found' }
            });
            return;
          }
          
          sendLog('QueryClient and QueryClientProvider found');
          
          var queryClient = new QueryClient();
          
          var root = ReactDOM.createRoot(document.getElementById('root'));
          root.render(
            React.createElement(QueryClientProvider, { client: queryClient },
              React.createElement(LivenessDetector, {
                config: {
                  apiBaseUrl: ${JSON.stringify(apiBaseUrl)},
                  token: ${JSON.stringify(token)},
                  endpoints: ${JSON.stringify(endpoints || {})}
                },
                onSuccess: function(data) {
                  sendMessageToRN('LIVENESS_COMPLETE', data);
                },
                onError: function(error) {
                  sendMessageToRN('LIVENESS_ERROR', { error: error });
                },
                onCancel: function() {
                  sendMessageToRN('LIVENESS_ERROR', { error: { message: 'Liveness cancelled by user' } });
                }
              })
            )
          );
          sendMessageToRN('WEBVIEW_READY', {});
        }
        
        // Start checking for globals
        checkAndInit();
      };
      
      // If DOMContentLoaded already fired, call initApp directly
      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', window.initApp);
      } else {
        window.initApp();
      }
    })();
  </script>
</body>
</html>
  `;
};
```

**Note:** This file is very large. Make sure to copy the entire content, including all the polyfills and scripts.

---

## 4. src/components/LivenessWebView.tsx

**Location:** `src/components/LivenessWebView.tsx`

**Description:** Main WebView component that handles permissions, HTTP server setup, and WebView configuration.

```typescript
import React, { useRef, useState, useEffect } from 'react';
import { View, StyleSheet, Alert, ActivityIndicator, Text, TouchableOpacity, Platform } from 'react-native';
import { WebView, WebViewMessageEvent } from 'react-native-webview';
import { Camera } from 'expo-camera';
import { getLivenessHTML, type LivenessConfig } from '../utils/htmlTemplate';
import { startLocalServer, stopLocalServer } from '../utils/localServer';

interface LivenessWebViewProps {
  config: LivenessConfig;
  onComplete?: (data: any) => void;
  onError?: (error: any) => void;
  onClose?: () => void;
}

export const LivenessWebView: React.FC<LivenessWebViewProps> = ({
  config,
  onComplete,
  onError,
  onClose,
}) => {
  const webViewRef = useRef<WebView>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [permissionsGranted, setPermissionsGranted] = useState(false);
  const [requestingPermissions, setRequestingPermissions] = useState(true);
  const [htmlFileUri, setHtmlFileUri] = useState<string | null>(null);

  const handleMessage = (event: WebViewMessageEvent) => {
    try {
      const data = JSON.parse(event.nativeEvent.data);

      switch (data.type) {
        case 'WEBVIEW_READY':
          console.log('WebView ready');
          setLoading(false);
          break;

        case 'SDK_LOADED':
          console.log('SDK loaded successfully');
          setLoading(false);
          break;

        case 'LIVENESS_COMPLETE':
          console.log('Liveness check completed:', data);
          setLoading(false);
          if (onComplete) {
            onComplete(data);
          }
          break;

        case 'LIVENESS_ERROR':
          console.error('Liveness error:', data.error);
          setError(data.error?.message || 'An error occurred');
          setLoading(false);
          if (onError) {
            onError(data.error);
          }
          break;

        case 'SDK_ERROR':
          console.error('SDK error:', data.error);
          setError(data.error?.message || 'Failed to load SDK');
          setLoading(false);
          if (onError) {
            onError(data.error);
          }
          break;

        case 'CAMERA_PERMISSIONS_GRANTED':
          console.log('✅ Camera permissions granted in WebView', data.hasAudio ? '(with audio)' : '(video only)');
          break;

        case 'CAMERA_PERMISSIONS_DENIED':
          console.error('❌ Camera permissions denied in WebView:', data.error);
          setError('Camera permissions were denied. Please grant camera permissions in Settings.');
          setLoading(false);
          if (onError) {
            onError({ message: 'Camera permissions denied' });
          }
          break;

        case 'WEBVIEW_LOG':
          console.log('📝 WebView:', data.message);
          break;

        default:
          break;
      }
    } catch (err) {
      console.error('Error parsing WebView message:', err);
    }
  };

  const handleError = (syntheticEvent: any) => {
    const { nativeEvent } = syntheticEvent;
    console.error('WebView error:', nativeEvent);
    setError('Failed to load liveness check');
    setLoading(false);
    if (onError) {
      onError({ message: 'WebView failed to load' });
    }
  };

  const requestCameraPermissions = async () => {
    try {
      setRequestingPermissions(true);
      setError(null);

      const { status: cameraStatus } = await Camera.requestCameraPermissionsAsync();
      const { status: microphoneStatus } = await Camera.requestMicrophonePermissionsAsync();

      console.log('Camera permission status:', cameraStatus);
      console.log('Microphone permission status:', microphoneStatus);

      if (cameraStatus === 'granted' && microphoneStatus === 'granted') {
        setPermissionsGranted(true);
        setRequestingPermissions(false);
        setLoading(false);
      } else {
        const missingPermissions = [];
        if (cameraStatus !== 'granted') missingPermissions.push('camera');
        if (microphoneStatus !== 'granted') missingPermissions.push('microphone');

        setError(`Please grant ${missingPermissions.join(' and ')} permissions in Settings.`);
        setRequestingPermissions(false);
        setLoading(false);

        Alert.alert(
          'Permissions Required',
          `This app needs ${missingPermissions.join(' and ')} permissions to work.`,
          [{ text: 'OK' }]
        );
      }
    } catch (err) {
      console.error('Error requesting permissions:', err);
      setError('Failed to request permissions');
      setRequestingPermissions(false);
    }
  };

  useEffect(() => {
    requestCameraPermissions();
  }, []);

  useEffect(() => {
    const createHtmlServer = async () => {
      if (!permissionsGranted) return;

      try {
        const htmlContent = getLivenessHTML(config);
        const httpUrl = await startLocalServer(htmlContent);
        setHtmlFileUri(httpUrl);
        console.log('✅ HTTP server started, serving HTML at:', httpUrl);
      } catch (err) {
        console.error('❌ Failed to start HTTP server:', err);
        setHtmlFileUri(null);
      }
    };

    if (permissionsGranted) {
      createHtmlServer();
    }

    return () => {
      stopLocalServer();
    };
  }, [permissionsGranted, config]);

  return (
    <View style={styles.container}>
      {requestingPermissions && (
        <View style={styles.loadingOverlay}>
          <ActivityIndicator size="large" color="#3498db" />
          <Text style={styles.loadingText}>Requesting camera permissions...</Text>
        </View>
      )}

      {error && (
        <View style={styles.errorContainer}>
          <Text style={styles.errorTitle}>Error</Text>
          <Text style={styles.errorMessage}>{error}</Text>
          <View style={styles.buttonContainer}>
            <TouchableOpacity style={styles.retryButton} onPress={() => {
              setError(null);
              requestCameraPermissions();
            }}>
              <Text style={styles.retryButtonText}>Retry</Text>
            </TouchableOpacity>
            {onClose && (
              <TouchableOpacity style={styles.closeButton} onPress={onClose}>
                <Text style={styles.closeButtonText}>Close</Text>
              </TouchableOpacity>
            )}
          </View>
        </View>
      )}

      {permissionsGranted && htmlFileUri && (
        <WebView
          ref={webViewRef}
          source={{ uri: htmlFileUri }}
          onMessage={handleMessage}
          onLoadEnd={() => {
            console.log('WebView load completed');
            setLoading(false);
          }}
          onError={handleError}
          onPermissionRequest={(request) => {
            const permission = request.nativeEvent.permission;
            if (permission === 'camera' || permission === 'microphone' || permission === 'media') {
              request.nativeEvent.request.allow();
              return true;
            }
            request.nativeEvent.request.deny();
            return false;
          }}
          style={styles.webview}
          javaScriptEnabled={true}
          domStorageEnabled={true}
          mediaPlaybackRequiresUserAction={false}
          allowsInlineMediaPlayback={true}
          mediaCapturePermissionGrantType="grant"
          allowsBackForwardNavigationGestures={false}
          mixedContentMode="always"
          originWhitelist={['*']}
          startInLoadingState={true}
          scalesPageToFit={true}
          bounces={false}
          allowsProtectedMedia={true}
          androidLayerType="hardware"
          androidHardwareAccelerationDisabled={false}
          androidMediaPlaybackRequiresUserAction={false}
        />
      )}
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#ffffff',
  },
  webview: {
    flex: 1,
  },
  loadingOverlay: {
    ...StyleSheet.absoluteFillObject,
    backgroundColor: 'rgba(255, 255, 255, 0.9)',
    justifyContent: 'center',
    alignItems: 'center',
  },
  loadingText: {
    marginTop: 16,
    fontSize: 16,
    color: '#333',
  },
  errorContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 24,
  },
  errorTitle: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#e74c3c',
    marginBottom: 16,
  },
  errorMessage: {
    fontSize: 16,
    color: '#333',
    textAlign: 'center',
    marginBottom: 24,
  },
  buttonContainer: {
    flexDirection: 'row',
    gap: 12,
  },
  retryButton: {
    backgroundColor: '#3498db',
    paddingHorizontal: 24,
    paddingVertical: 12,
    borderRadius: 8,
  },
  retryButtonText: {
    color: '#ffffff',
    fontSize: 16,
    fontWeight: '600',
  },
  closeButton: {
    backgroundColor: '#95a5a6',
    paddingHorizontal: 24,
    paddingVertical: 12,
    borderRadius: 8,
  },
  closeButtonText: {
    color: '#ffffff',
    fontSize: 16,
    fontWeight: '600',
  },
});
```

---

## 5. src/screens/LivenessScreen.tsx (Optional Example)

**Location:** `src/screens/LivenessScreen.tsx`

**Description:** Example screen component showing how to use the `LivenessWebView` component. This is optional and can be customized to fit your app's needs.

```typescript
import React, { useState } from "react";
import {
  View,
  StyleSheet,
  Text,
  TouchableOpacity,
  Alert,
  SafeAreaView,
  StatusBar,
} from "react-native";
import { LivenessWebView } from "../components/LivenessWebView";
import type { LivenessConfig } from "../utils/htmlTemplate";

export const LivenessScreen: React.FC = () => {
  const [isLivenessActive, setIsLivenessActive] = useState(false);
  const [result, setResult] = useState<any>(null);

  // Configuration - Update these with your actual API details
  const config: LivenessConfig = {
    apiBaseUrl: "https://your-api-url.com", // Replace with your API base URL
    token: "your-api-token", // Replace with your API token
    endpoints: {
      createSession: "/ext-verification?appCode={yourAppCode}&email={email}",
      verify: "/ext-verification/{sessionId}?appCode={yourAppCode}&email={email}"
    },
  };

  const handleStartLiveness = () => {
    setIsLivenessActive(true);
    setResult(null);
  };

  const handleComplete = (data: any) => {
    console.log("Liveness completed:", data);
    setResult({
      success: true,
      data,
      timestamp: new Date().toISOString(),
    });
    setIsLivenessActive(false);

    Alert.alert("Success", "Liveness verification completed successfully!", [
      {
        text: "OK",
        onPress: () => {
          // Handle success - navigate or update state
        },
      },
    ]);
  };

  const handleError = (error: any) => {
    console.error("Liveness error:", error);
    setIsLivenessActive(false);

    Alert.alert(
      "Error",
      error?.message || "Liveness verification failed. Please try again.",
      [
        {
          text: "OK",
          style: "default",
        },
        {
          text: "Retry",
          onPress: () => {
            handleStartLiveness();
          },
        },
      ],
    );
  };

  const handleClose = () => {
    setIsLivenessActive(false);
    setResult(null);
  };

  if (isLivenessActive) {
    return (
      <SafeAreaView style={styles.container}>
        <StatusBar barStyle="dark-content" />
        <View style={styles.header}>
          <TouchableOpacity onPress={handleClose} style={styles.closeButton}>
            <Text style={styles.closeButtonText}>✕ Close</Text>
          </TouchableOpacity>
          <Text style={styles.headerTitle}>Face Verification</Text>
          <View style={styles.placeholder} />
        </View>
        <LivenessWebView
          config={config}
          onComplete={handleComplete}
          onError={handleError}
          onClose={handleClose}
        />
      </SafeAreaView>
    );
  }

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="dark-content" />
      <View style={styles.content}>
        <Text style={styles.title}>Liveness SDK</Text>
        <Text style={styles.subtitle}>
          Face verification using @finclusionaibuild/liveness-sdk
        </Text>

        {result && (
          <View style={styles.resultContainer}>
            <Text style={styles.resultTitle}>
              {result.success ? "✅ Success" : "❌ Failed"}
            </Text>
            <Text style={styles.resultText}>
              {result.success
                ? "Liveness verification completed successfully!"
                : "Liveness verification failed."}
            </Text>
          </View>
        )}

        <TouchableOpacity
          style={styles.startButton}
          onPress={handleStartLiveness}
        >
          <Text style={styles.startButtonText}>Start Liveness Check</Text>
        </TouchableOpacity>
      </View>
    </SafeAreaView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#ffffff",
  },
  header: {
    flexDirection: "row",
    alignItems: "center",
    justifyContent: "space-between",
    paddingHorizontal: 16,
    paddingVertical: 12,
    backgroundColor: "#ffffff",
    borderBottomWidth: 1,
    borderBottomColor: "#e0e0e0",
  },
  closeButton: {
    padding: 8,
  },
  closeButtonText: {
    fontSize: 16,
    color: "#3498db",
    fontWeight: "600",
  },
  headerTitle: {
    fontSize: 18,
    fontWeight: "600",
    color: "#333",
  },
  placeholder: {
    width: 60,
  },
  content: {
    flex: 1,
    padding: 20,
    justifyContent: "center",
  },
  title: {
    fontSize: 28,
    fontWeight: "bold",
    color: "#333",
    marginBottom: 8,
    textAlign: "center",
  },
  subtitle: {
    fontSize: 16,
    color: "#666",
    marginBottom: 32,
    textAlign: "center",
  },
  resultContainer: {
    backgroundColor: "#f8f9fa",
    padding: 16,
    borderRadius: 8,
    marginBottom: 24,
    borderWidth: 1,
    borderColor: "#e0e0e0",
  },
  resultTitle: {
    fontSize: 20,
    fontWeight: "600",
    marginBottom: 8,
  },
  resultText: {
    fontSize: 16,
    color: "#666",
    marginBottom: 8,
  },
  startButton: {
    backgroundColor: "#3498db",
    paddingVertical: 16,
    paddingHorizontal: 32,
    borderRadius: 8,
    marginBottom: 24,
    alignItems: "center",
  },
  startButtonText: {
    color: "#ffffff",
    fontSize: 18,
    fontWeight: "600",
  },
});
```

---

## Important Notes

1. **Version Numbers**: Update the SDK version numbers in `bundleLoader.ts` and `htmlTemplate.ts` to match the version you have installed in `package.json`.

2. **File Paths**: Adjust import paths in `LivenessWebView.tsx` and `LivenessScreen.tsx` to match your project structure.

3. **API Configuration**: Update the `config` object in `LivenessScreen.tsx` with your actual API URL and token.

4. **Dependencies**: Make sure you have installed all required dependencies:

   ```bash
   npm install @finclusionaibuild/liveness-sdk @tanstack/react-query expo-camera expo-http-server react-native-webview
   ```

5. **Permissions**: Don't forget to configure permissions in `app.json` as described in the implementation guide.

6. **Development Build**: Remember that `expo-http-server` requires a development build. You cannot use Expo Go.

---

## Next Steps

After copying these files:

1. Update version numbers in `bundleLoader.ts` and `htmlTemplate.ts`
2. Configure `app.json` with permissions
3. Run `npx expo prebuild --clean`
4. Create `android/local.properties` with your SDK path
5. Build and test: `npx expo run:android` or `npx expo run:ios`

For detailed implementation instructions, refer to the main implementation guide.
