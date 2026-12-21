# 04. JavaScript Runtime

## Runtime Overview

`SuwatteJsRuntime` is the core execution engine of `suwatte-kit`. It hosts an isolated QuickJS virtual machine per extension, bridges asynchronous JS Promises to Kotlin `suspend` functions, and exposes all required Suwatte globals.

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
    private val webViewBridge: SuwatteWebViewBridge? = null
) : Closeable
```

Each `SuwatteJsRuntime` instance owns:
- A dedicated single-thread executor (`suwatte-qjs-<sourceId>`) because QuickJS contexts are thread-affine.
- A `kotlinx.coroutines.sync.Mutex` (`vmMutex`) ensuring serialized access to the VM across concurrent coroutines.
- Isolated `objectStore` and `secureStore` maps for persistent/session key-value storage.

---

## QuickJS Integration

`suwatte-kit` uses `io.github.dokar3:quickjs-kt:1.1.0`.
- Host functions are registered via `qjs.function(...)` (synchronous) and `qjs.asyncFunction(...)` (suspending, e.g. HTTP requests on `Dispatchers.IO` and timers via `kotlinx.coroutines.delay`).
- Promises returned by JS `async` delegate methods are awaited using `CompletableDeferred<String>` callbacks (`__sk_resolve` and `__sk_reject`).

---

## Bootstrap Process

On the first call to `runDelegateCall(...)`, `ensureBootstrapped()` performs the following steps once per runtime:

1. Creates `QuickJs.create(vmDispatcher)`.
2. Installs `JsoupCheerioBridge` (`globalThis.cheerio`).
3. Installs native host bindings (`__sk_http`, `__sk_sleep`, `__sk_store*`, `__sk_crypto*`, `__sk_wv*`, `__sk_decodeHtmlEntities`, base64 helpers).
4. Evaluates `JsoupCheerioBridge.CHEERIO_JS_SHIM`.
5. Evaluates `RUNTIME_POLYFILLS_JS` (globals: `HttpClient`, `NetworkClient`, `ObjectStore`, `SecureStore`, `Application`, `Crypto`, `URL`, `URLSearchParams`, `TextEncoder`, `TextDecoder`, `moment`, `require`, error classes, and optional `WebView`).
6. Strips leading `"use ..."` directives from `scriptContent` and evaluates the `.stt` bundle.
7. Evaluates `DELEGATE_BOOTSTRAP_JS` to resolve `__sk_delegate` from `SourcePackage.bootstrap()` or `STTPackage.Target`.

---

## Kotlin Suspend API

All JS delegate calls are exposed as clean Kotlin `suspend` functions on `SuwatteJsRuntime`, returning strongly typed `SuwatteModels` data classes:

- `getConfiguration(): SuwatteSourceConfiguration`
- `getSetupState(): SuwatteSetupState`
- `getHomePage(): SuwatteHomePage`
- `getItemList(request, page): SuwattePagedItemList`
- `getItemPage(key, page): SuwatteItemPageResponse`
- `getPageSectionItems(sectionKey, pageKey): List<SuwatteItem>`
- `getSearchResults(request, page): SuwattePagedItemList`
- `search(query, page): SuwattePagedItemList`
- `getSortOptions(): SuwatteSortOptions`
- `getSearchFilters(): List<SuwatteSearchFilter>`
- `getSearchScopes(): SuwatteSearchScopes?`
- `getSearchOptions(scopeId): SuwatteSearchOptions`
- `getContent(contentId): SuwatteContent`
- `getChapters(contentId): List<SuwatteChapter>`
- `getChapterPages(contentId, chapterId): List<SuwatteChapterPage>`
- `getChapterText(contentId, chapterId): SuwatteChapterText`
- `resolveImageRequest(imageUrl, headers, contextJson): SuwatteResolvedImageRequest`

---

## Runtime Lifecycle

`SuwatteJsRuntime` implements `java.io.Closeable`. Always close runtimes when they are no longer needed (or use `.use { ... }`, or `SuwatteKitManager.closeAll()`):

```kotlin
SuwatteJsRuntime(source, script).use { runtime ->
    val home = runtime.getHomePage()
}
```

Calling `close()` closes the QuickJS instance and shuts down the dedicated `vmDispatcher` executor thread.

---

## Error Handling

- JavaScript exceptions thrown inside `async` delegate methods are caught in the wrapper IIFE and propagated to Kotlin as `RuntimeException` containing both the JS error message and JS stack trace.
- HTTP status failures inside `HttpClient` throw `HttpError` (or `NetworkError` in `NetworkClient`) inside JS unless `validateStatus` accepts the status code.
- If a source throws `SourceError`, `ChapterUnavailableError`, `ChapterLockedError`, or `CloudflareError`, the error name and message are preserved in the thrown Kotlin exception.
