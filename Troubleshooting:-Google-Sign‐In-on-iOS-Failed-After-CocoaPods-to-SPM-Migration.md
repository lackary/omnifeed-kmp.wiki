# Troubleshooting: Google Sign-In on iOS Returns `NULL` After CocoaPods to SPM Migration

## Overview

After migrating the iOS dependency management from CocoaPods to **Swift Package Manager (SPM)**, Google Sign-In worked seamlessly on Android but failed on iOS. Clicking the "Sign in with Google" button in the Compose Multiplatform UI resulted in no response, with the following console logs:

```text
AppDelegate: Firebase configured.
[AppScreen] App Screen Launched
[LoginScreen] Captured ShowGoogleSignIn effect
[LoginScreen] Tokens are NULL, flow aborted
```

---

## Root Cause Analysis

### 1. Behavior Under CocoaPods
When using the Kotlin Multiplatform CocoaPods plugin (`kotlin("native.cocoapods")`), declaring `pod("GoogleSignIn")` in `build.gradle.kts` automatically generated Kotlin cinterop bindings under the package `cocoapods.GoogleSignIn.GIDSignIn`. 

`IosAuthManager.kt` directly invoked Objective-C bindings from Kotlin:
```kotlin
import cocoapods.GoogleSignIn.GIDSignIn

GIDSignIn.sharedInstance.signInWithPresentingViewController(rootViewController) { result, error -> ... }
```

### 2. What Broke During SPM Migration
When migrating away from CocoaPods:
1. The CocoaPods Gradle Plugin was removed, eliminating the auto-generated `cocoapods.GoogleSignIn.*` cinterop stubs.
2. To allow the Kotlin module to compile without build errors during the migration, `IosAuthManager.kt` was updated with a stub implementation that immediately returned `null`:
   ```kotlin
   override suspend fun signInWithGoogle(context: Any?): GoogleAuthTokens? {
       logger.d { "iOS Google Sign-In is handled via KMPAuth / SPM in UI" }
       return null // ❌ Always returned NULL
   }
   ```
3. Consequently, whenever the MVI contract captured the `ShowGoogleSignIn` side effect, `authManager.signInWithGoogle(context)` returned `null` immediately without presenting the iOS Google Sign-In UI modal.

---

## Solution Architecture: Kotlin <-> Swift Bridge

In Swift Package Manager (SPM) architecture, `GoogleSignIn-iOS` is linked directly to the native iOS app target (`import GoogleSignIn` in Swift). 

To bridge Kotlin Multiplatform business logic with native SPM packages without needing complex custom cinterop definitions in Kotlin, we implement a **`GoogleSignInProvider` Delegate Pattern**:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Compose UI (LoginScreen)
    participant KMP as IosAuthManager (Kotlin)
    participant Swift as SwiftGoogleSignInProvider (Swift)
    participant SDK as GIDSignIn (iOS SPM SDK)

    User->>UI: Click "Sign in with Google"
    UI->>KMP: authManager.signInWithGoogle(context)
    KMP->>Swift: googleSignInProvider.signIn(...)
    Swift->>SDK: GIDSignIn.sharedInstance.signIn(withPresenting: topVC)
    SDK->>User: Display Google Sign-In Sheet
    User->>SDK: Select Account & Grant Permission
    SDK-->>Swift: Return user (idToken, accessToken)
    Swift-->>KMP: completion(GoogleAuthTokens)
    KMP-->>UI: Return GoogleAuthTokens
    UI->>UI: Notify ViewModel with Tokens & Complete Auth
```

---

## Implementation Details

### Step 1: Define `GoogleSignInProvider` in Kotlin

Updated `IosAuthManager.kt` to define a delegate interface and handle asynchronous completion using `suspendCancellableCoroutine`:

**File:** `omnifeed-auth/src/iosMain/kotlin/io/lackstudio/omnifeed/auth/utils/IosAuthManager.kt`

```kotlin
package io.lackstudio.omnifeed.auth.utils

import co.touchlab.kermit.Logger
import kotlinx.coroutines.suspendCancellableCoroutine
import platform.Foundation.NSURL
import platform.UIKit.UIApplication
import kotlin.coroutines.resume

interface GoogleSignInProvider {
    fun signIn(completion: (GoogleAuthTokens?) -> Unit)
    fun signOut() {}
}

class IosAuthManager : AuthManager {

    companion object {
        private var googleSignInProvider: GoogleSignInProvider? = null

        fun setGoogleSignInProvider(provider: GoogleSignInProvider?) {
            googleSignInProvider = provider
        }

        fun getGoogleSignInProvider(): GoogleSignInProvider? = googleSignInProvider
    }

    private var _redirectUrl: String? = null
    private var _clientId: String? = null
    private var _successHtml: String? = null

    override fun setRedirectUrl(url: String) { _redirectUrl = url }
    override fun setClientId(id: String) { _clientId = id }
    override fun setSuccessHtml(html: String) { _successHtml = html }

    private val logger = Logger.withTag("IosAuthManager")

    override fun getRedirectUrl(): String {
        return _redirectUrl ?: "omnihub://auth/callback"
    }

    override fun startLogin(authUrl: String) {
        val nsUrl = NSURL.URLWithString(authUrl) ?: return

        if (UIApplication.sharedApplication.canOpenURL(nsUrl)) {
            UIApplication.sharedApplication.openURL(
                nsUrl,
                mapOf<Any?, Any>(),
                null
            )
        }
    }

    override suspend fun signInWithOAuthPopup(authUrl: String): String? {
        throw UnsupportedOperationException("OAuth popup is only supported on Web")
    }

    override suspend fun signInWithGoogle(context: Any?): GoogleAuthTokens? {
        val provider = googleSignInProvider
        if (provider == null) {
            logger.w { "googleSignInProvider is not configured in IosAuthManager" }
            return null
        }
        return suspendCancellableCoroutine { continuation ->
            provider.signIn { tokens ->
                if (continuation.isActive) {
                    continuation.resume(tokens)
                }
            }
        }
    }

    override suspend fun signOut() {
        logger.d { "iOS Google Sign-Out executed" }
        googleSignInProvider?.signOut()
    }
}
```

---

### Step 2: Implement & Register Delegate in Swift

Implemented `SwiftGoogleSignInProvider` conforming to `GoogleSignInProvider` and registered it in `OmniAppDelegate` on application startup.

**File:** `iosApp/iosApp/OmniAppDelegate.swift`

```swift
import Foundation
import UIKit
import FirebaseCore
import GoogleSignIn
import Shared

class SwiftGoogleSignInProvider: NSObject, GoogleSignInProvider {
    @MainActor
    func signIn(completion: @escaping (GoogleAuthTokens?) -> Void) {
        guard let windowScene = UIApplication.shared.connectedScenes.first as? UIWindowScene,
              let rootVC = windowScene.windows.first(where: { $0.isKeyWindow })?.rootViewController else {
            print("❌ [GoogleSignIn] Error: Unable to find key window rootViewController")
            completion(nil)
            return
        }
        
        var topVC = rootVC
        while let presented = topVC.presentedViewController {
            topVC = presented
        }

        GIDSignIn.sharedInstance.signIn(withPresenting: topVC) { result, error in
            if let error = error {
                print("❌ [GoogleSignIn] Error: \(error.localizedDescription)")
                completion(nil)
                return
            }
            guard let user = result?.user, let idToken = user.idToken?.tokenString else {
                print("❌ [GoogleSignIn] Error: Missing idToken")
                completion(nil)
                return
            }
            let accessToken = user.accessToken.tokenString
            let tokens = GoogleAuthTokens(idToken: idToken, accessToken: accessToken)
            completion(tokens)
        }
    }

    func signOut() {
        GIDSignIn.sharedInstance.signOut()
    }
}

class OmniAppDelegate: NSObject, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil
    ) -> Bool {
        FirebaseApp.configure()
        print("🚀 AppDelegate: Firebase configured.")

        // Register the Swift Google Sign-In Provider to Kotlin's IosAuthManager
        IosAuthManager.companion.setGoogleSignInProvider(provider: SwiftGoogleSignInProvider())
        return true
    }

    func application(
        _ app: UIApplication,
        open url: URL,
        options: [UIApplication.OpenURLOptionsKey : Any] = [:]
    ) -> Bool {
        return GIDSignIn.sharedInstance.handle(url)
    }
}
```

---

## Key Benefits of This Solution

1. **Clean Separation of Concerns**: Kotlin Multiplatform handles business logic, state management, and coroutines, while Swift handles UI presentation and native SPM SDK interaction.
2. **No Maintenance of Custom cinterop**: Avoids maintaining `.def` files or cinterop headers for SPM libraries in Kotlin Gradle scripts.
3. **Multiplatform Compatibility**: Maintains a unified `AuthManager` interface across Android, iOS, Desktop, and Web targets.