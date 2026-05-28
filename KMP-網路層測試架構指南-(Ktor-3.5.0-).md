## 背景說明

隨著專案升級至 Ktor 3.5.0，Ktor 底層對**協程生命週期 (Coroutine Lifecycle)** 與 **虛擬時間 (Virtual Time)** 的檢查變得極度嚴格。

過去我們習慣在 `@BeforeTest` 中透過 Koin 建立全局的 `HttpClient`。但在 Kotlin Multiplatform (KMP) 的測試環境中，這種寫法會導致測試作用域 (`TestScope`) 無法管理外部的背景協程，進而在 JVM 與 iOS 平台上引發大量的 `UncompletedCoroutinesError` 與 `JobCancellationException`。

為了解決這個問題，本專案的網路層單元測試已全面棄用 Koin 注入，改採 **測試設備模式 (Test Fixture Pattern)** 與自訂的 DSL (`runUnsplashTest`) 來隔離測試環境。

---

## 常見錯誤與原因解析

在舊版架構中，開發者可能會遇到以下四種崩潰，了解它們有助於避免未來踩坑：

### 1. 協程洩漏 (UncompletedCoroutinesError)
- **原因**：在 `runTest` 外部 (如 `@BeforeTest`) 建立 `HttpClient`，測試結束時 Ktor 的背景 Job 仍在運行。
- **解法**：確保 `HttpClient` 在 `runTest` 內部建立，並在 `finally` 區塊中執行 `.close()`。

### 2. 引擎被提前擊殺 (JobCancellationException)
- **原因**：多個測試共用同一個 `MockEngine` 實體。當第一個測試呼叫 `client.close()` 時，底層引擎也會被關閉，導致後續測試拿到「已死亡的引擎」。
- **解法**：每個測試必須取得全新的 `MockEngine` 實例。

### 3. 假性網路超時 (HttpRequestTimeoutException: 15000 ms expired)
- **原因**：Ktor 3.5.0 將 `HttpTimeout` 完美接軌了 `runTest` 的虛擬時間。當設定 timeout 為 15 秒時，測試排程器會瞬間快轉 15 秒，導致請求還沒發出就直接超時崩潰。
- **解法**：在單元測試專用的 `KtorConfig` 中，將 `requestTimeoutMillis` 等超時設定覆寫為 `null`。

### 4. Android JVM 日誌閃退 (Log not mocked)
- **原因**：在本地端執行 `:testAndroidHostTest` 時，Kermit 的 `platformLogWriter()` 會試圖呼叫 Android 原生 Logcat，引發 RuntimeException。
- **解法**：測試環境的 Logger 必須替換為 `CommonWriter()`。

---

## 全新測試架構：BaseUnsplashTest

為了解決上述問題，我們建立了 `BaseUnsplashTest` 作為所有網路層測試的基底類別。它封裝了 `UnsplashTestEnvironment`，確保每個測試方法都能獲得絕對乾淨、獨立的依賴實例。

### 核心設計機制

- **完全隔離**：每次執行測試時，都會在內部建立獨立的 `client`、`engine`、`apiService` 與 `repository`。
- **自動資源回收**：透過自訂的 `runUnsplashTest` 區塊，底層會使用 `try...finally` 保證每次測試結束後自動呼叫 `client.close()` 與 `engine.close()`。
- **無依賴注入**：測試類別中不再需要使用 `startKoin` 與 `by inject()`，大幅降低生命週期死結的風險。

---

## 開發者指南：如何撰寫新的單元測試？

當你需要為新的 API 或 Repository 撰寫單元測試時，請嚴格遵守以下步驟：

### 步驟 1：繼承 BaseUnsplashTest 並移除 Koin
不要在測試類別中宣告 `by inject()`，直接繼承基底類別即可。

```kotlin
// ❌ 錯誤寫法 (會導致協程洩漏)
class UnsplashApiServiceImplTest : BaseKoinTest() {
    private val apiService: UnsplashApiService by inject()
}

// ✅ 正確寫法
class UnsplashApiServiceImplTest : BaseUnsplashTest() {
    // 直接使用基底類別提供的 unsplashApiService、unsplashRepository 等屬性
}
```

### 步驟 2：使用 runUnsplashTest 取代 runTest
將測試方法中的 = runTest { 替換為 = runUnsplashTest {。

```kotlin
@Test
fun `getUserPublicProfile should return success`() = runUnsplashTest {
    // 這裡的 unsplashApiService 是由 runUnsplashTest 動態建立的全新實例
    val user = unsplashApiService.getUserPublicProfile("test_user")
    
    assertEquals("test_user", user.username)
    
    // 測試結束後，底層會自動執行 close()，不需手動處理
}
```

### 步驟 3：新增 API Mock 資料的規範
如果需要擴充 UnsplashMockEngine 的假資料：
請務必確認 MockEngine.kt 中的 UnsplashMockEngine 是透過 get() 提供實例，絕對不可寫成全域常數。

```kotlin
// ❌ 錯誤：全域共用，會導致後續測試崩潰
// val UnsplashMockEngine = MockEngine { ... }

// ✅ 正確：工廠模式，每次呼叫產生新引擎
val UnsplashMockEngine get() = MockEngine { request ->
    // 實作回傳邏輯
}
```

