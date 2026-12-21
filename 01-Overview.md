# 01. Overview

## Introduction

**suwatte-kit** is a lightweight Kotlin/JVM and Android library for discovering, installing, and executing **Suwatte (`.stt`) JavaScript extensions** outside of the iOS Suwatte app. It embeds a sandboxed **QuickJS** JavaScript engine (`quickjs-kt`) paired with **OkHttp**, **Jsoup**, and **JVM cryptography** to run both modern v7 (`SourcePackage`) and legacy v5/v6 (`STTPackage`) extension bundles behind a clean Kotlin `suspend` API.

---

## Features

- **Suwatte `.stt` Runtime (`SuwatteJsRuntime`)**: Executes modern `SourcePackage.bootstrap()` delegates as well as legacy `STTPackage.Target` extensions behind one unified Kotlin `suspend` API.
- **Full Native Bridge Suite**: Implements `HttpClient`, `HttpRequest`, `HttpResponse`, `HttpHeaders` (with async request/response interceptors), `NetworkClient`, `ObjectStore`, `SecureStore`, `Application`, `Crypto` (`md5`, `sha256`, `aesDecrypt`, `xorKeystream`), `URL` / `URLSearchParams`, and `TextEncoder` / `TextDecoder`.
- **Jsoup-Backed Cheerio & Module Shims**: Provides `cheerio.load(html)` via `JsoupCheerioBridge` alongside `require()` shims for `cheerio`, `moment`, `he`, and `crypto-js`.
- **Optional Native WebView Bridge (`SuwatteWebViewBridge`)**: Allows Android/desktop host apps to plug in a real WebView for `"use webkit"` sources (`WebView.load`, `evaluate`, `request`, `invalidate`).
- **Repository Catalog Parser (`SuwatteRepoParser`)**: Fetches and parses both `sources.json` (v7) and `runners.json` (v5/v6) catalogs.
- **Extension Manager (`SuwatteKitManager`)**: Downloads, caches, lists, loads, and uninstalls `.stt` bundles in any local directory.
- **Offline Chapter Downloader (`SuwatteChapterDownloader`)**: Downloads manga/comic pages (with `willRequestImage` and `imageReferer` header injection) and novel text (`getChapterText`) with reactive `Flow<SuwatteDownloadStatus>` progress.

---

## Architecture

```
+-------------------------------------------------------------------+
|                        Host App (Android / JVM)                   |
+-------------------------------------------------------------------+
          |                       |                        |
          v                       v                        v
+------------------+   +---------------------+   +------------------+
| SuwatteRepoParser|   |  SuwatteKitManager  |   | SuwatteChapter   |
| (sources.json /  |   | (install, cache,    |   | Downloader       |
|  runners.json)   |   |  list, uninstall)   |   | (Flow progress)  |
+------------------+   +---------------------+   +------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                        SuwatteJsRuntime                           |
|  - Single-thread QuickJS VM + Mutex                               |
|  - Polyfills (HttpClient, NetworkClient, ObjectStore, Crypto...)  |
|  - SourcePackage.bootstrap() / STTPackage.Target adapter          |
+-------------------------------------------------------------------+
          |                       |                        |
          v                       v                        v
+------------------+   +---------------------+   +------------------+
|      OkHttp      |   | JsoupCheerioBridge  |   | SuwatteWebView   |
| (HTTP + Headers) |   | (cheerio / he)      |   | Bridge (optional)|
+------------------+   +---------------------+   +------------------+
```

---

## Project Structure

```
suwatte-kit/
├── build.gradle.kts
├── settings.gradle.kts
└── src/
    ├── main/kotlin/com/suwattekit/
    │   ├── SuwatteModels.kt            # All data classes, enums, filters, download states
    │   ├── SuwatteRepoParser.kt        # sources.json & runners.json catalog parser
    │   ├── SuwatteJsRuntime.kt         # QuickJS VM, polyfills, native bindings, delegate API
    │   ├── SuwatteKitManager.kt        # Disk installation, caching, lifecycle management
    │   ├── SuwatteChapterDownloader.kt # Reactive page & novel chapter downloader
    │   ├── SuwatteWebViewBridge.kt     # Optional WebView bridge contract
    │   └── JsoupCheerioBridge.kt       # Jsoup-backed cheerio.load(html) implementation
    └── test/kotlin/com/suwattekit/
        ├── SuwatteKitTest.kt           # Unit & integration tests
        └── AllSourcesSmokeTest.kt      # Multi-repo compatibility smoke tests
```
