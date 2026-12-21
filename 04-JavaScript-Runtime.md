## Runtime Overview

`SuwatteJsRuntime` is the engine that actually executes a `.stt` extension.

Normally, you don't construct `SuwatteJsRuntime` yourself — `SuwatteKitManager.getOrLoadSource(...)` creates and caches it for you. You only construct it directly if you want to run an in-memory script in a test or one-off script.

---

## Creating a Runtime

```kotlin
class SuwatteJsRuntime(
    val sourceInfo: SuwatteCatalogSource,
    private val scriptContent: String,
    private val httpClient: OkHttpClient = defaultHttpClient,
    private val objectStore: MutableMap<String, String> = ConcurrentHashMap(),
    private val secureStore: MutableMap<String, String> = ConcurrentHashMap(),
    private val isSafeModeEnabled: Boolean = false,
    private val webViewBridge: SuwatteWebViewBridge? = null,
    private val callTimeoutMs: Long = DEFAULT_CALL_TIMEOUT_MS
) : Closeable
```

| Parameter | What It's For |
| :--- | :--- |
| `sourceInfo` | Catalog metadata for the source (`id`, `name`, `config`, etc.). |
| `scriptContent` | The raw `.stt` JavaScript text. |
| `httpClient` | Custom OkHttpClient (for proxies, cookies, logging, etc.). |
| `objectStore` / `secureStore` | Backing key-value maps (managed automatically by `SuwatteKitManager`). |
| `isSafeModeEnabled` | Reported to the extension via `Application.getContentIntent()`. |
| `webViewBridge` | Optional `SuwatteWebViewBridge` for `"use webkit"` extensions. |
| `callTimeoutMs` | Max time per JS call before timing out and resetting the VM (`<= 0` disables). |

---

## How Thread Safety & Timeouts Work

QuickJS contexts are single-threaded — calling the same VM from two threads at once would crash. `SuwatteJsRuntime` solves this automatically:

1. **Dedicated Thread**: Each runtime creates one daemon thread (`suwatte-qjs-<sourceId>`).
2. **Mutex Lock**: Every `suspend` method acquires `vmMutex`, so concurrent calls from your UI or coroutines queue up safely.
3. **Timeout & Auto-Recovery**: If a JS call hangs past `callTimeoutMs` (for example, an infinite loop), `SuwatteJsRuntime` cancels the call, destroys the wedged QuickJS VM (`resetVmAfterFailure()`), and throws `SuwatteRuntimeException`. The next call automatically starts a fresh VM.

---

## What Happens on First Call (Bootstrap)

Creating a `SuwatteJsRuntime` is instant — it **does not** parse the JavaScript yet. On your very first `suspend` call (like `getHomePage()`), it lazily runs `ensureBootstrapped()`:

1. Starts a QuickJS VM on the runtime's thread.
2. Installs native bridges (`HttpClient`, `NetworkClient`, `ObjectStore`, `SecureStore`, `Application`, `Crypto`, `cheerio`, `WebView`, etc.).
3. Strips any leading `"use httpclient";` / `"use webkit";` directive and evaluates the `.stt` file.
4. Calls `SourcePackage.bootstrap()` (or wraps `STTPackage.Target` for legacy extensions).

Every call after that reuses the already-warm VM.

---

## Runtime Lifecycle (`close`)

`SuwatteJsRuntime` implements `Closeable`. Always close it when finished (or call `manager.closeAll()` on app exit) so its background thread stops:

```kotlin
SuwatteJsRuntime(source, script).use { runtime ->
    val home = runtime.getHomePage()
}
```

---

## Error Handling

All JavaScript errors and timeouts are thrown as **`SuwatteRuntimeException`**, which includes the `sourceId` and the full JS stack trace:

```kotlin
try {
    val results = runtime.search("Solo Leveling")
} catch (e: SuwatteRuntimeException) {
    println("Source ${e.sourceId} failed: ${e.message}")
}
```
