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

## 深入探討：為什麼舊版不會出錯，升級 3.5.0 卻全數崩潰？

許多開發者在升級時會產生疑問：「如果程式碼寫法有瑕疵，為什麼在 Ktor 3.4.x 或更早的版本測試都能順利通過？」

答案在於：**Ktor 3.5.0 修復了底層排程器的行為，使其完美接軌了 Kotlin 的「虛擬時間」。**

* **舊版 Ktor (3.4.x 及以前)：**
  過去，Ktor 的 `HttpTimeout` 插件在底層啟動計時器時，並沒有正確繼承測試環境的排程器。因此，它的倒數計時看的是**「真實時間 (Real Time)」**。因為 `MockEngine` 回傳資料的速度極快（通常不到 0.01 秒），真實時間根本還沒達到設定的 15 秒，測試就已順利通過。這其實是舊版 Ktor 的一個缺陷，卻陰錯陽差地掩蓋了測試環境與超時設定的衝突。
* **Ktor 3.5.0 (現在)：**
  Ktor 團隊大幅強化了與 `kotlinx.coroutines.test` 的整合。現在，`HttpTimeout` 插件被強制綁定到了 `runTest` 的**「虛擬時間 (Virtual Time)」**軸上。
  根據 Kotlin 官方 `runTest` 的特性，為了讓測試快速執行，排程器只要遇到 `delay()` 就會**瞬間將虛擬時間快轉**。因此，當 Ktor 啟動 15 秒 (`15000ms`) 的超時等待時，`runTest` 會瞬間將時間撥快 15 秒，導致請求連發出的機會都沒有，就當場觸發 `HttpRequestTimeoutException`。

這並非 Ktor 3.5.0 壞了，反而是它變得「行為極度正確」，精準地在測試中模擬了超時機制，才讓我們必須在單元測試中明確將 timeout 設為 `null` 來關閉此功能。

---

## 官方參考文獻

如果您需要追溯此架構變更的底層技術討論，可參閱以下官方文檔與 Issue Tracker：

1. **Ktor 3.5.0 Timeout 崩潰災情 (JetBrains YouTrack)**
   - **Issue**: [KTOR-9596: HttpTimeout: HttpRequestTimeoutException on any request with runTest and request timeout defined since 3.5.0](https://youtrack.jetbrains.com/issue/KTOR-9596)
   - **說明**：社群開發者回報升級 3.5.0 後，`runTest` 結合 `requestTimeout` 必定引發崩潰的官方追蹤紀錄，證實了 Ktor 生命週期行為的重大改變。
2. **虛擬時間快轉與沙盒機制 (Kotlin Coroutines 官方文檔)**
   - **文件**: [Kotlinx Coroutines Test - `runTest`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/run-test.html)
   - **說明**：官方明文記載 `runTest` 內部的 `TestCoroutineScheduler` 會忽略真實等待，將 `delay` 瞬間跳過（Skipping delays）並快轉虛擬時間，這是導致假性超時的根本原因。
   - **文件**: [TestScope and uncompleted coroutines](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/-test-scope/index.html)
   - **說明**：解釋了 `TestScope` 為何會在測試結束時，嚴格檢查並拋出 `UncompletedCoroutinesError`，這也是我們必須放棄 `@BeforeTest` 共用 Client，改採 `runUnsplashTest` 確保每次獨立 `close()` 的理論基礎。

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

