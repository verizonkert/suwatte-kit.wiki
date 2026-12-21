## Introduction

**suwatte-kit** is a lightweight, standalone **Kotlin/JVM and Android** library for discovering, validating, installing, caching, and executing **Suwatte (`.stt`) JavaScript extensions** without requiring the iOS Suwatte application or Node.js.

Suwatte extensions are compiled JavaScript bundles distributed in two generations:
- **Modern v7 extensions (`SourcePackage`)**: Built in TypeScript with `@suwatte/toolchain` and `esbuild`, served from `sources.json` catalogs.
- **Legacy v5/v6 extensions (`STTPackage.Target`)**: Built with `@suwatte/daisuke` and `browserify`, served from `runners.json` catalogs.

**suwatte-kit** executes both formats inside a sandboxed **QuickJS** engine (`quickjs-kt`), backed by **OkHttp** for networking, **Jsoup** for HTML/Cheerio DOM parsing and entity decoding, and **JVM `MessageDigest` / `Cipher`** for native cryptography and AES-256-GCM persistent storage. All extension calls are exposed through a clean, strongly typed **Kotlin `suspend` API**.

---

## Features

| Capability | Component | Details |
| :--- | :--- | :--- |
| **Unified `.stt` Runtime** | `SuwatteJsRuntime` | Runs both v7 `SourcePackage.bootstrap()` delegates and v5/v6 `STTPackage.Target` runners behind one Kotlin `suspend` API, with configurable `callTimeoutMs`, automatic VM reset on timeout, and `SuwatteRuntimeException`. |
| **HTTP & Interceptors** | `HttpClient` / `NetworkClient` | OkHttp-backed `HttpClient` (with async request/response interceptors, `HttpHeaders`, `HttpRequest`, `HttpResponse`, `HttpError`) and legacy `NetworkClient(builder)`. |
| **Persistent & Encrypted Stores** | `SuwatteStorage` | `DiskSuwatteStoreProvider` persists `ObjectStore` (`object_store.json`) and AES-256-GCM encrypted `SecureStore` (`secure_store.enc`), plus TTL-based `SuwatteResourceCache`. |
| **Native Cryptography** | `Crypto` & `crypto-js` | JVM-backed `md5`, `sha256`, `aesDecrypt` (AES-CBC PKCS#5/PKCS#7), `xorKeystream` (`lcg` & `xorshift32`), plus `require("crypto-js")` with OpenSSL `Salted__` / `EVP_BytesToKey`. |
| **Cheerio & Module Shims** | `JsoupCheerioBridge` | Jsoup-backed `cheerio.load(html)` + `require()` shims for `cheerio`, `moment`, `he`, `crypto-js`, and `@suwatte/daisuke`. |
| **Optional WebView Bridge** | `SuwatteWebViewBridge` | Pluggable native WebView contract (`load`, `evaluate`, `request`, `invalidate`) for `"use webkit"` sources. |
| **Dual Catalog Parser** | `SuwatteRepoParser` | Fetches and parses both `sources.json` (v7) and `runners.json` (v5/v6), with `isSupported()` and `supportedSources()` filtering. |
| **Manager & Validator** | `SuwatteKitManager`, `SuwatteExtensionValidator` | Validates scripts (size, syntax, optional SHA-256, optional QuickJS bootstrap dry-run), installs, checks updates (`checkForUpdates`, `updateFromRemote`, `installOrUpdate`), verifies integrity (`verifyIntegrity`), caches runtimes, and uninstalls. |
| **Offline Downloader & Queue** | `SuwatteChapterDownloader`, `SuwatteDownloadQueue` | Downloads image pages (with `resume` support, `willRequestImage`, and `imageReferer`) and novel text via `Flow<SuwatteDownloadStatus>`, plus multi-chapter queuing with bounded concurrency, `pause`, `resume`, `retry`, `cancel`, and `StateFlow<List<SuwatteDownloadTask>>`. |

---

## Architecture

```
+-------------------------------------------------------------------------+
|                        Host Application (Android / JVM)                 |
+-------------------------------------------------------------------------+
          |                         |                          |
          v                         v                          v
+--------------------+   +----------------------+   +---------------------+
|  SuwatteRepoParser |   |  SuwatteKitManager   |   | SuwatteDownloadQueue|
|  - fetchCatalog()  |   |  - installFromRemote |   | - enqueue / pause   |
|  - parseSourcesJson|   |  - checkForUpdates() |   | - resume / retry    |
|  - sources.json /  |   |  - verifyIntegrity() |   | - SuwatteChapter    |
|    runners.json    |   |  - SuwatteExtension  |   |   Downloader (Flow) |
+--------------------+   |    Validator         |   +---------------------+
                         +----------------------+
                                    |
          +-------------------------+-------------------------+
          v                                                   v
+-----------------------------------+       +-----------------------------+
|         SuwatteJsRuntime          |       |       SuwatteStorage        |
|  - Single-Thread Executor + Mutex |       | - DiskSuwatteStoreProvider  |
|  - callTimeoutMs + VM Reset       |       |   (object_store.json &      |
|  - QuickJS + Polyfills + Shims    |       |    AES-256-GCM secure_store)|
|  - SourcePackage / STTPackage     |       | - SuwatteResourceCache (TTL)|
+-----------------------------------+       +-----------------------------+
          |                         |                          |
          v                         v                          v
+--------------------+   +----------------------+   +---------------------+
|    OkHttp 4.12     |   | JsoupCheerioBridge  |   | SuwatteWebViewBridge|
| (HTTP / Cache)     |   | (cheerio / he)      |   | (Optional WebView)  |
+--------------------+   +----------------------+   +---------------------+
```

---

## Project Structure

```
suwatte-kit/
├── build.gradle.kts                          # Pure Kotlin/JVM library + Maven Publish config
├── settings.gradle.kts                       # Root project + optional :android-sample include
├── gradle.properties
├── LICENSE                                   # Apache License 2.0
├── README.md
└── src/
    ├── main/kotlin/com/suwattekit/
    │   ├── SuwatteModels.kt                  # Models, enums, filters, validation & update types
    │   ├── SuwatteRepoParser.kt              # sources.json & runners.json fetcher and parser
    │   ├── SuwatteJsRuntime.kt               # QuickJS VM, timeout/reset, polyfills, delegate API
    │   ├── SuwatteKitManager.kt              # Disk installation, updates, integrity, runtime cache
    │   ├── SuwatteExtensionValidator.kt      # Script validation, SHA-256 checksums, version compare
    │   ├── SuwatteStorage.kt                 # DiskSuwatteStoreProvider (AES-GCM) & SuwatteResourceCache
    │   ├── SuwatteChapterDownloader.kt       # Reactive Flow-based page & novel downloader (with resume)
    │   ├── SuwatteDownloadQueue.kt           # Concurrent multi-chapter queue (pause/resume/retry/cancel)
    │   ├── SuwatteWebViewBridge.kt           # Interface for native WebView session evaluation
    │   └── JsoupCheerioBridge.kt             # Jsoup-backed cheerio.load(html) & jQuery traversal
    └── test/kotlin/com/suwattekit/
        ├── SuwatteKitTest.kt                 # Core runtime, repo, and WebView integration tests
        ├── SuwatteResponsibilitiesTest.kt    # Validator, persistent/encrypted stores, cache, timeout, queue tests
        └── AllSourcesSmokeTest.kt            # Large-scale smoke tests across 140+ extensions
```
