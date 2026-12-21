## Runtime Overview

`SuwatteJsRuntime` wraps an isolated **QuickJS** virtual machine (`com.dokar.quickjs.QuickJs`) for a single Suwatte extension. Because QuickJS contexts are not thread-safe, every `SuwatteJsRuntime` confines all VM creation, evaluation, and disposal to a dedicated single-thread executor and guards every call with a coroutine `Mutex` and a configurable `callTimeoutMs`.

---

## SuwatteJsRuntime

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

### Constructor Parameters

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `sourceInfo` | Required | Metadata for the source (`id`, `name`, `config`, etc.). |
| `scriptContent` | Required | Raw `.stt` JavaScript bundle text. |
| `httpClient` | `defaultHttpClient` | OkHttpClient used for all `HttpClient` / `NetworkClient` calls. |
| `objectStore` | `ConcurrentHashMap()` | Backing map for `globalThis.ObjectStore`. |
| `secureStore` | `ConcurrentHashMap()` | Backing map for `globalThis.SecureStore`. |
| `isSafeModeEnabled` | `false` | Value returned by `Application.getContentIntent().isSafeModeEnabled`. |
| `webViewBridge` | `null` | Optional `SuwatteWebViewBridge`; when non-null, installs `globalThis.WebView`. |
| `callTimeoutMs` | `DEFAULT_CALL_TIMEOUT_MS` | Per-call timeout in milliseconds (`<= 0` disables timeout). |

---

## QuickJS Integration

`SuwatteJsRuntime` uses `io.github.dokar3:quickjs-kt:1.1.0`:
- **Dispatcher**: `Executors.newSingleThreadExecutor { Thread(r, "suwatte-qjs-${sourceInfo.id}").apply { isDaemon = true } }.asCoroutineDispatcher()`
- **Synchronization**: `vmMutex.withLock` serializes every delegate call.
- **Timeout & Automatic VM Recovery**: Inside `runDelegateCall`, if `callTimeoutMs > 0L`, the call is wrapped in `withTimeout(callTimeoutMs)`. If a JS call hangs (e.g. an infinite loop or stalled promise), `resetVmAfterFailure()` tears down the wedged QuickJS instance and executor and spins up a fresh one so subsequent calls recover cleanly, then throws `SuwatteRuntimeException`.
- **Async Host Functions**: Registered via `qjs.asyncFunction(...)` so network calls (`__sk_http`), timers (`__sk_sleep`), and WebView operations (`__sk_wv*`) suspend without blocking the QuickJS thread.

---

## Bootstrap Process

`ensureBootstrapped()` lazily initializes the VM on the first delegate call:

1. **Create VM**: `QuickJs.create(vmDispatcher)`.
2. **Install Cheerio Native Bindings**: `JsoupCheerioBridge().install(qjs)` registers `__pb_cheerio_*` functions.
3. **Install Host Bindings**: `installHostBindings(qjs)` registers HTTP, sleep, store, safe mode, Base64, Crypto, HTML entity decoding, and WebView bindings.
4. **Evaluate Cheerio JS Shim**: `JsoupCheerioBridge.CHEERIO_JS_SHIM` creates `globalThis.cheerio.load(html)`.
5. **Evaluate Runtime Polyfills**: `RUNTIME_POLYFILLS_JS` defines `global`/`window`/`self`, `console`, `atob`/`btoa`, `setTimeout`/`setInterval`, `TextEncoder`/`TextDecoder`, `URL`/`URLSearchParams`, `moment`, `crypto-js`, `require()`, `ObjectStore`, `SecureStore`, `Application`, `Crypto`, `HttpHeaders`, `HttpRequest`, `HttpResponse`, `HttpError`, `HttpClient`, `NetworkClient`, error classes, and `WebView` (if `webViewBridge != null`).
6. **Evaluate Extension Bundle**: Strips leading `"use ..."` directives via regex and evaluates the `.stt` script.
7. **Evaluate Delegate Bootstrap**: `DELEGATE_BOOTSTRAP_JS` resolves `__sk_delegate` and defines normalization helpers (`__sk_normalizeItem`, `__sk_normalizePagedItemList`, `__sk_normalizeChapter`, `__sk_normalizeContent`, `__sk_normalizeChapterPage`, `__sk_normalizeFilters`).

---

## Kotlin Suspend API

Every JS method returns a normalized JSON string that Kotlin parses into immutable data classes:
- `__sk_normalizeItem`: Ensures `id`, `title`, `rating`, `context`, etc. are present.
- `__sk_normalizeChapter`: Normalizes `Date` objects and ISO strings to `dateIso`, `number` defaulting to `-1.0`, and `index`.
- `__sk_normalizeFilters`: Handles both `@suwatte/toolchain` `PropWrapper` format (`{ select: { props } }`, `{ picker: { props } }`, `{ toggle: ... }`, `{ text: ... }`) and `{ type, props }` format.

---

## Runtime Lifecycle

```kotlin
// Manual lifecycle
val runtime = SuwatteJsRuntime(source, script)
try {
    val home = runtime.getHomePage()
} finally {
    runtime.close()
}

// Or via Closeable.use
SuwatteJsRuntime(source, script).use { runtime ->
    val results = runtime.search("Solo Leveling")
}
```

Calling `close()` closes `qjsInstance`, resets `isBootstrapped = false`, closes `vmDispatcher`, and calls `executor.shutdownNow()`.

---

## Error Handling

All runtime failures are wrapped in **`SuwatteRuntimeException`**:

```kotlin
class SuwatteRuntimeException(
    val sourceId: String,
    message: String,
    cause: Throwable? = null
) : RuntimeException("[$sourceId] $message", cause)
```

- **JS Exceptions**: Caught in the wrapper async IIFE, reporting `(e.message || String(e)) + "\n" + (e.stack || "")` via `SuwatteRuntimeException(sourceInfo.id, msg)`.
- **Call Timeouts**: Throws `SuwatteRuntimeException` after resetting the wedged VM (`resetVmAfterFailure()`).
- **Custom Suwatte Errors**: `SourceError`, `ChapterUnavailableError`, `ChapterLockedError`, `CloudflareError`, `NetworkError`, and `HttpError` preserve their `name` and `message`.
