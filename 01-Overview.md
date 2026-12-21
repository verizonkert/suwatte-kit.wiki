## Introduction

**suwatte-kit** is a lightweight, standalone **Kotlin/JVM and Android** library for discovering, installing, caching, and executing **Suwatte (`.stt`) JavaScript extensions** without requiring the iOS Suwatte application or Node.js.

Suwatte extensions are compiled JavaScript bundles distributed in two generations:
- **Modern v7 extensions (`SourcePackage`)**: Built in TypeScript with `@suwatte/toolchain` and `esbuild`, served from `sources.json` catalogs.
- **Legacy v5/v6 extensions (`STTPackage.Target`)**: Built with `@suwatte/daisuke` and `browserify`, served from `runners.json` catalogs.

**suwatte-kit** executes both formats inside a sandboxed **QuickJS** engine (`quickjs-kt`), backed by **OkHttp** for networking, **Jsoup** for HTML/Cheerio DOM parsing and entity decoding, and **JVM `MessageDigest` / `Cipher`** for native cryptography. All extension calls are exposed through a clean, strongly typed **Kotlin `suspend` API**.

---

## Features

| Capability | Component | Details |
| :--- | :--- | :--- |
| **Unified `.stt` Runtime** | `SuwatteJsRuntime` | Runs both v7 `SourcePackage.bootstrap()` delegates and v5/v6 `STTPackage.Target` runners behind one Kotlin `suspend` API. |
| **Thread-Safe QuickJS VM** | `SuwatteJsRuntime` | Single-thread executor (`suwatte-qjs-<sourceId>`) + `Mutex` guarantees safe coroutine concurrency. |
| **HTTP & Interceptors** | `HttpClient` / `NetworkClient` | OkHttp-backed `HttpClient` (with async request/response interceptors, `HttpHeaders`, `HttpRequest`, `HttpResponse`, `HttpError`) and legacy `NetworkClient(builder)`. |
| **Key-Value Persistence** | `ObjectStore` / `SecureStore` | Separate JSON-serialized `STTStore` instances (`get`, `set`, `remove`, `string`, `boolean`, `number`, `stringArray`, `object`). |
| **Native Cryptography** | `Crypto` & `crypto-js` | Hardware/JVM-backed `md5`, `sha256`, `aesDecrypt` (AES-CBC PKCS#5/PKCS#7), `xorKeystream` (`lcg` & `xorshift32`), plus `require("crypto-js")` with OpenSSL `Salted__` / `EVP_BytesToKey`. |
| **Cheerio & Module Shims** | `JsoupCheerioBridge` | Jsoup-backed `cheerio.load(html)` + `require()` shims for `cheerio`, `moment`, `he`, `crypto-js`, and `@suwatte/daisuke`. |
| **Optional WebView Bridge** | `SuwatteWebViewBridge` | Pluggable native WebView contract (`load`, `evaluate`, `request`, `invalidate`) for `"use webkit"` sources. |
| **Dual Catalog Parser** | `SuwatteRepoParser` | Fetches and parses both `sources.json` (v7) and `runners.json` (v5/v6), resolving `.stt` script URLs and thumbnail URLs. |
| **Extension Manager** | `SuwatteKitManager` | Installs from remote URL or raw script string, persists `metadata.json` + `source.stt`, caches runtimes, lists, and uninstalls. |
| **Offline Downloader** | `SuwatteChapterDownloader` | Downloads image pages (with `willRequestImage` + `imageReferer` headers) and novel text (`html`/`txt`) with `Flow<SuwatteDownloadStatus>` progress. |

---

## Architecture

```
+-------------------------------------------------------------------------+
|                        Host Application (Android / JVM)                 |
+-------------------------------------------------------------------------+
          |                         |                          |
          v                         v                          v
+--------------------+   +----------------------+   +---------------------+
|  SuwatteRepoParser |   |  SuwatteKitManager   |   | SuwatteChapter      |
|  - fetchCatalog()  |   |  - installFromRemote |   | Downloader          |
|  - parseSourcesJson|   |  - installFromScript |   | - downloadChapter   |
|  - sources.json /  |   |  - getOrLoadSource   |   |   Pages()           |
|    runners.json    |   |  - listInstalled()   |   | - downloadChapter   |
+--------------------+   |  - uninstall()       |   |   Text()            |
                         +----------------------+   +---------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|                            SuwatteJsRuntime                             |
|  +-------------------------------------------------------------------+  |
|  | Single-Thread Executor (suwatte-qjs-<id>) + Kotlin Mutex          |  |
|  +-------------------------------------------------------------------+  |
|  | QuickJS VM:                                                       |  |
|  |   1. JsoupCheerioBridge.CHEERIO_JS_SHIM                           |  |
|  |   2. RUNTIME_POLYFILLS_JS (HttpClient, NetworkClient, ObjectStore,|  |
|  |      SecureStore, Application, Crypto, URL, TextEncoder, moment,  |  |
|  |      require('cheerio'|'moment'|'he'|'crypto-js'), WebView)       |  |
|  |   3. Compiled .stt Bundle (SourcePackage / STTPackage)            |  |
|  |   4. DELEGATE_BOOTSTRAP_JS + __sk_createLegacyAdapter             |  |
|  +-------------------------------------------------------------------+  |
+-------------------------------------------------------------------------+
          |                         |                          |
          v                         v                          v
+--------------------+   +----------------------+   +---------------------+
|    OkHttp 4.12     |   | Jsoup 1.18.1 + JCA   |   | SuwatteWebViewBridge|
|  HTTP / Headers /  |   | DOM Selectors / HTML |   | (Optional Android   |
|  Query / Cookies   |   | Entities / AES / MD5 |   |  WebView / Custom)  |
+--------------------+   +----------------------+   +---------------------+
```

---

## Project Structure

```
suwatte-kit/
â”œâ”€â”€ build.gradle.kts                          # Pure Kotlin/JVM library + Maven Publish config
â”œâ”€â”€ settings.gradle.kts                       # Root project + optional :android-sample include
â”œâ”€â”€ gradle.properties
â”œâ”€â”€ LICENSE                                   # Apache License 2.0
â”œâ”€â”€ README.md
â””â”€â”€ src/
    â”œâ”€â”€ main/kotlin/com/suwattekit/
    â”‚   â”œâ”€â”€ SuwatteModels.kt                  # All @Serializable models, enums, filters, download states
    â”‚   â”œâ”€â”€ SuwatteRepoParser.kt              # sources.json & runners.json fetcher and parser
    â”‚   â”œâ”€â”€ SuwatteJsRuntime.kt               # QuickJS VM, polyfills, host bindings, delegate suspend API
    â”‚   â”œâ”€â”€ SuwatteKitManager.kt              # Local disk storage, runtime cache, install/uninstall
    â”‚   â”œâ”€â”€ SuwatteChapterDownloader.kt       # Reactive Flow-based page & novel chapter downloader
    â”‚   â”œâ”€â”€ SuwatteWebViewBridge.kt           # Interface for native WebView session evaluation
    â”‚   â””â”€â”€ JsoupCheerioBridge.kt             # Jsoup-backed cheerio.load(html) & jQuery traversal
    â””â”€â”€ test/kotlin/com/suwattekit/
        â”œâ”€â”€ SuwatteKitTest.kt                 # Unit & integration tests (mock + real repos + WebView)
        â””â”€â”€ AllSourcesSmokeTest.kt            # Large-scale smoke tests across 140+ extensions
```
