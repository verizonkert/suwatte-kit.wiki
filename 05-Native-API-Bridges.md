## What Are Native Bridges?

JavaScript inside QuickJS has no built-in way to make network requests, parse HTML, encrypt data, or save settings. **Native bridges** are the Kotlin/JVM implementations that `suwatte-kit` exposes to JavaScript so Suwatte extensions work just like they do on iOS.

As a library user, **you don't call these bridges directly** — extensions call them inside JS. You only configure them (for example, passing an `OkHttpClient`, `persistStores = true`, or a `SuwatteWebViewBridge`).

---

## Networking (`HttpClient` & `NetworkClient`)

Extensions make HTTP requests through `HttpClient` (modern v7) or `NetworkClient` (legacy v5/v6). Behind the scenes, `suwatte-kit` executes every request using **OkHttp**:

- **Features supported**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `baseUrl`, query `params`, `cookies`, binary `Uint8Array` / `string` / JSON bodies, custom `timeout`, `validateStatus`, and `async` request/response interceptors.
- **Default `User-Agent`**: Automatically sends `SuwatteJsRuntime.DEFAULT_USER_AGENT` if the extension doesn't specify one.
- **Customizing**: Pass your own `OkHttpClient` to `SuwatteKitManager` or `SuwatteJsRuntime` to add logging, proxies, or a shared `CookieJar`.

---

## Persistent Storage (`ObjectStore` & `SecureStore`)

Extensions use two key-value stores:
- **`ObjectStore`**: For preferences, cached genres, and non-sensitive settings.
- **`SecureStore`**: For login tokens, session cookies, and credentials.

When using `SuwatteKitManager` with `persistStores = true` *(enabled by default)*, `DiskSuwatteStoreProvider` automatically saves both to disk per extension:

| Store | File on Disk | Protection |
| :--- | :--- | :--- |
| `ObjectStore` | `<extensionsDir>/<sourceId>/object_store.json` | Atomic JSON write |
| `SecureStore` | `<extensionsDir>/<sourceId>/secure_store.enc` | **AES-256-GCM** encrypted using `.suwatte_keystore` |

> **Tip:** You can also pass your own `SuwatteStoreProvider` (for example, backed by Android `EncryptedSharedPreferences`) or set `persistStores = false` for in-memory-only testing.

---

## HTML Parsing & Module Shims

Many extensions (especially legacy `runners.json` sources) import Node/npm libraries. `suwatte-kit` provides fast native implementations for:

| JS Global / `require(...)` | Backed By | What It Provides |
| :--- | :--- | :--- |
| `cheerio` / `require("cheerio")` | `JsoupCheerioBridge` (Jsoup) | `cheerio.load(html)`, CSS selectors, DOM traversal (`find`, `parent`, `next`, `each`, `map`, `text`, `html`, `attr`, etc.) |
| `require("he")` | Jsoup `Parser.unescapeEntities` | HTML entity decoding (`decode`, `unescape`) |
| `require("moment")` | Built-in JS shim | Date parsing & arithmetic (`subtract`, `add`, `unix`, `toDate`, `toISOString`) |
| `Crypto` & `require("crypto-js")` | JVM `MessageDigest` & `Cipher` | `md5`, `sha256`, `aesDecrypt`, `xorKeystream` (`lcg` & `xorshift32`), and `CryptoJS.AES.decrypt` (including OpenSSL `Salted__` / `EVP_BytesToKey`) |
| `URL` / `URLSearchParams` / `TextEncoder` / `TextDecoder` | Built-in polyfills | Standard Web URL and UTF-8 encoding APIs |

---

## App Info (`Application`)

Extensions can query `Application` for safe-mode status and device info:
- `Application.getContentIntent()` returns `{ isSafeModeEnabled }` (configured via `SuwatteKitManager(..., isSafeModeEnabled = ...)`).
- `Application.getAppInfo()` reports supported features (`contentIntent`, `setupState`, `searchScopes`, `appInfo`, `preferredLanguages`, `networkState`, `sourceErrors`).

---

## Optional WebView (`SuwatteWebViewBridge`)

Some extensions (`"use webkit"`) require a real browser engine to run site JavaScript. Pass a `SuwatteWebViewBridge` implementation (such as `AndroidWebViewBridge` in the sample app) to `SuwatteKitManager` to enable `globalThis.WebView` (`load`, `evaluate`, `request`, `invalidate`).
