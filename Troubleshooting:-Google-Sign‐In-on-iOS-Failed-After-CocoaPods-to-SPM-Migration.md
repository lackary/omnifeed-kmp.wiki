# Troubleshooting: Google Sign-In on iOS Returns `NULL` After CocoaPods to SPM Migration

## Overview

After migrating the iOS dependency management from CocoaPods to **Swift Package Manager (SPM)**, Google Sign-In worked as expected on Android but failed on iOS. Clicking the "Sign in with Google" button in the Compose Multiplatform UI resulted in no action, with the following console logs:

```text
AppDelegate: Firebase configured.
[AppScreen] App Screen Launched
[LoginScreen] Captured ShowGoogleSignIn effect
[LoginScreen] Tokens are NULL, flow aborted
```

---

## Historical Background & Evolution

### 1. Original CocoaPods Implementation (Before Migration)

When using the Kotlin Multiplatform CocoaPods plugin (`kotlin("native.cocoapods")`), declaring `pod("GoogleSignIn")` in `build.gradle.kts` automatically generated Objective-C cinterop bindings in Kotlin under the `cocoapods.GoogleSignIn.*` package.

`IosAuthManager.kt` called `GIDSignIn` directly from Kotlin code:

```kotlin
package io.lackstudio.omnifeed.auth.utils

import co.touchlab.kermit.Logger
import cocoapods.GoogleSignIn.GIDSignIn
import kotlinx.cinterop.ExperimentalForeignApi
import kotlinx.coroutines.suspendCancellableCoroutine
import platform.Foundation.NSURL
import platform.UIKit.UIApplication
import platform.UIKit.UIViewController
import platform.UIKit.UIWindow
import kotlin.coroutines.resume

class IosAuthManager : AuthManager {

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

    @OptIn(ExperimentalForeignApi::class)
    override suspend fun signInWithGoogle(context: Any?): GoogleAuthTokens? =
        suspendCancellableCoroutine { continuation ->
            val rootViewController = getRootViewController()
            if (rootViewController == null) {
                continuation.resume(null)
                return@suspendCancellableCoroutine
            }

            // Direct call to CocoaPods-generated Objective-C cinterop bindings
            GIDSignIn.sharedInstance.signInWithPresentingViewController(rootViewController) { result, error ->
                if (error != null) {
                    logger.d { "iOS Google Sign-In Error: ${error.localizedDescription}" }
                    continuation.resume(null)
                } else {
                    val idToken = result?.user?.idToken?.tokenString
                    val accessToken = result?.user?.accessToken?.tokenString

                    if (idToken != null) {
                        continuation.resume(GoogleAuthTokens(idToken, accessToken))
                    } else {
                        continuation.resume(null)
                    }
                }
            }
        }

    @OptIn(ExperimentalForeignApi::class)
    override suspend fun signOut() {
        GIDSignIn.sharedInstance.signOut()
    }

    private fun getRootViewController(): UIViewController? {
        val keyWindow = UIApplication.sharedApplication.windows.asSequence()
            .mapNotNull { it as? UIWindow }
            .firstOrNull { it.isKeyWindow() }
        return keyWindow?.rootViewController ?: UIApplication.sharedApplication.keyWindow?.rootViewController
    }
}
```

---

### 2. Root Cause of Failure After SPM Migration

When migrating away from CocoaPods to Swift Package Manager (SPM):
1. **Loss of Auto-Generated Bindings**: Removing the CocoaPods Gradle Plugin eliminated the auto-generated `cocoapods.GoogleSignIn.*` cinterop package.
2. **Temporary Stubbing**: To allow the Kotlin module to compile during the SPM migration without missing `import cocoapods.GoogleSignIn` errors, `IosAuthManager.kt` was temporarily stubbed with a placeholder:
   ```kotlin
   override suspend fun signInWithGoogle(context: Any?): GoogleAuthTokens? {
       logger.d { "iOS Google Sign-In is handled via KMPAuth / SPM in UI" }
       return null // ❌ Always returned NULL
   }
   ```
3. **Execution Failure**: Whenever the MVI contract captured the `ShowGoogleSignIn` side effect, `authManager.signInWithGoogle(context)` immediately returned `null`, printing `[LoginScreen] Tokens are NULL, flow aborted`.

---

## Solution Architecture: Kotlin <-> Swift Bridge

In SPM architecture, `GoogleSignIn-iOS` is linked directly at the native Swift app level (`import GoogleSignIn` in Swift). 

Rather than maintaining custom `.def` cinterop files in Kotlin Gradle scripts, we establish a **`GoogleSignInProvider` Delegate Pattern** bridging Kotlin Multiplatform logic with Swift:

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
    SDK->>User: Display Google Sign-In Modal
    User->>SDK: Select Account & Grant Permission
    SDK-->>Swift: Return user (idToken, accessToken)
    Swift-->>KMP: completion(GoogleAuthTokens)
    KMP-->>UI: Return GoogleAuthTokens
    UI->>UI: Pass tokens to ViewModel & Complete Login
```

---

## Current Solution Implementation

### Step 1: Define Delegate Provider in Kotlin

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

### Step 2: Implement Delegate in Swift (`OmniAppDelegate.swift`)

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

        // Register Swift Provider to Kotlin's IosAuthManager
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

## Comparison Summary

| Feature | CocoaPods Architecture | Swift Package Manager (SPM) Architecture |
| :--- | :--- | :--- |
| **Binding Generator** | `kotlin("native.cocoapods")` Gradle Plugin | Native Swift SPM Package Linking (`import GoogleSignIn`) |
| **Kotlin Import** | `import cocoapods.GoogleSignIn.GIDSignIn` | Custom Delegate Interface (`GoogleSignInProvider`) |
| **SDK Call Location** | Directly inside Kotlin `iosMain` | Inside Swift (`SwiftGoogleSignInProvider`) |
| **Maintenance** | Auto-generated by CocoaPods plugin | Native Swift SDK invocation, clean KMP delegation |

---

## Key Benefits of This Solution

1. **Clean Separation of Concerns**: Kotlin Multiplatform handles business logic, state management, and coroutines, while Swift handles UI presentation and native SPM SDK interaction.
2. **No Maintenance of Custom cinterop**: Avoids maintaining `.def` files or cinterop headers for SPM libraries in Kotlin Gradle scripts.
3. **Multiplatform Compatibility**: Maintains a unified `AuthManager` interface across Android, iOS, Desktop, and Web targets.