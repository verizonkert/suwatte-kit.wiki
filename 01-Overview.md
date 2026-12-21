## What is `suwatte-kit`?

**suwatte-kit** is a Kotlin library for **Android and JVM** apps that want to run **Suwatte (`.stt`) extensions** — the JavaScript plugins used to browse, search, read, and download manga, manhwa, comics, and light novels.

Instead of rewriting scrapers in Kotlin, `suwatte-kit` embeds a fast, sandboxed **QuickJS** JavaScript engine (`quickjs-kt`) and provides all the networking, HTML parsing, storage, and cryptography APIs that Suwatte extensions expect.

---

## How Everything Fits Together

When your app uses `suwatte-kit`, four main classes work together:

```
1. SuwatteRepoParser       Fetches a repo (sources.json or runners.json) -> List of available sources
         |
         v
2. SuwatteKitManager       Validates & downloads a .stt file to disk, caches its runtime
         |
         v
3. SuwatteJsRuntime        Runs the .stt file in QuickJS & exposes Kotlin suspend functions
         |                   (backed by OkHttp, Jsoup, AES-GCM Disk Storage, and optional WebView)
         v
4. SuwatteChapterDownloader / SuwatteDownloadQueue
                           Downloads chapter pages or novel text with progress & pause/resume
```

---

## Key Features at a Glance

- **Runs Both Extension Generations**: Supports modern v7 (`SourcePackage` / `sources.json`) and legacy v5/v6 (`STTPackage.Target` / `runners.json`) extensions behind one unified Kotlin API.
- **Safe, Non-Blocking QuickJS**: Each extension gets its own thread-confined QuickJS VM, coroutine `Mutex`, and configurable `callTimeoutMs` (automatically resetting a wedged VM if a script hangs).
- **Zero-Setup Native Bridges**: Built-in `HttpClient` / `NetworkClient` (OkHttp), `cheerio` (Jsoup), `Crypto` (`md5`, `sha256`, `aesDecrypt`, `xorKeystream`), `require("crypto-js" | "moment" | "he")`, and optional `SuwatteWebViewBridge`.
- **Persistent & Encrypted Storage**: `ObjectStore` (`object_store.json`) and AES-256-GCM encrypted `SecureStore` (`secure_store.enc`) persist across app restarts, plus a TTL-based `SuwatteResourceCache`.
- **Built-in Validation & Updates**: Checks SHA-256 checksums, script size/safety, optional QuickJS bootstrap dry-runs (`SuwatteExtensionValidator`), and version updates (`checkForUpdates`, `installOrUpdate`).
- **Offline Downloading & Queueing**: Single-chapter `Flow` downloads with `resume` support (`SuwatteChapterDownloader`) and a concurrent multi-chapter queue with `pause`, `resume`, `retry`, and `cancel` (`SuwatteDownloadQueue`).

---

## Project Structure

```
suwatte-kit/
├── build.gradle.kts                          # Pure Kotlin/JVM library + Maven Publish
├── settings.gradle.kts                       # Root project + optional :android-sample
└── src/
    ├── main/kotlin/com/suwattekit/
    │   ├── SuwatteRepoParser.kt              # Parses sources.json & runners.json repos
    │   ├── SuwatteKitManager.kt              # Installs, updates, validates & caches extensions
    │   ├── SuwatteExtensionValidator.kt      # Script checks, SHA-256, version comparison
    │   ├── SuwatteJsRuntime.kt               # QuickJS VM, polyfills & Kotlin suspend API
    │   ├── SuwatteStorage.kt                 # Persistent/encrypted stores & resource cache
    │   ├── SuwatteChapterDownloader.kt       # Page & novel downloader (with resume)
    │   ├── SuwatteDownloadQueue.kt           # Concurrent multi-chapter download queue
    │   ├── SuwatteWebViewBridge.kt           # Optional native WebView bridge interface
    │   ├── JsoupCheerioBridge.kt             # Jsoup-backed cheerio.load(html)
    │   └── SuwatteModels.kt                  # All data classes, enums & status types
    └── test/kotlin/com/suwattekit/
        ├── SuwatteKitTest.kt                 # Core runtime, repo & WebView tests
        ├── SuwatteResponsibilitiesTest.kt    # Validator, storage, timeout & queue tests
        └── AllSourcesSmokeTest.kt            # Live smoke tests across 140+ extensions
```
