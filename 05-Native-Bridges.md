# 05. Native Bridges

## Bridge Overview

`SuwatteJsRuntime` injects native host bridges into QuickJS so Suwatte extensions can perform networking, key-value storage, cryptography, HTML parsing, and optional WebView evaluation without Node.js or browser APIs.

---

## HTTP Client

`HttpClient(config?)` is the standard v7 networking class backed by **OkHttp**:

- Supports `get(url, cfg)`, `post(url, body, cfg)`, `put(url, body, cfg)`, `patch(url, body, cfg)`, `delete(url, cfg)`, `head(url, cfg)`, and `request(config)`.
- Applies `config.baseUrl`, default `headers`, `params`, `cookies`, `timeout`, and `validateStatus`.
- Defaults `User-Agent` to `SuwatteJsRuntime.DEFAULT_USER_AGENT` if not provided by the extension.

Legacy `NetworkClient(builder?)` is also provided for `STTPackage` and older sources, supporting `requestTransformers`, `responseTransformers`, `statusValidator`, `get`, `post`, and `request`.

---

## HTTP Requests

`HttpRequest` normalizes:
- Relative URLs against `clientConfig.baseUrl`
- `method` (default `"GET"`)
- `headers` (`HttpHeaders`)
- `params` (query parameters appended via OkHttp's `HttpUrl.Builder`, supporting scalar and array values)
- `cookies` (serialized into the `Cookie` header)
- `body` (`Uint8Array` sent as binary bytes, `string` as UTF-8 text, or plain JS objects serialized as `application/json`)
- `timeout` (per-request override in milliseconds)

---

## HTTP Responses

`HttpResponse` exposes:
- `status: number`, `url: string`, `headers: HttpHeaders`, `request: HttpRequest`, `ok: boolean`
- `async text(): Promise<string>`
- `async json(): Promise<any>`
- `async bytes(): Promise<Uint8Array>`
- `async arrayBuffer(): Promise<ArrayBuffer>`
- `replaceBody(body)` and `rebuild(patch)` for response interceptors

---

## HTTP Headers

`HttpHeaders` provides case-insensitive header lookup and manipulation:
- `get(name)`, `has(name)`, `set(name, value)`, `delete(name)`, `entries()`, `toJSON()`.

---

## Interceptors

`HttpClient.interceptors.request.use(fn)` and `HttpClient.interceptors.response.use(fn)` support `async` interceptor functions. Request interceptors run sequentially before OkHttp dispatch; response interceptors run sequentially after receiving the response and before `validateStatus` is checked.

---

## ObjectStore

`ObjectStore` is backed by the runtime's `objectStore: MutableMap<String, String>` (JSON-serialized values). It implements Suwatte's `STTStore` API:
- `get(key)`, `set(key, value)`, `remove(key)`
- Typed helpers: `string(key)`, `boolean(key)`, `number(key)`, `stringArray(key)`, `object(key)`

---

## SecureStore

`SecureStore` implements the same `STTStore` API backed by `secureStore: MutableMap<String, String>`, separated from `ObjectStore` for auth tokens and sensitive credentials.

---

## Application

`Application` exposes app environment metadata:
- `getContentIntent()` → `{ isSafeModeEnabled }` (controlled by `SuwatteJsRuntime(..., isSafeModeEnabled = ...)`)
- `getAppInfo()` → `{ version: "7.2.1", build: 12, platform: "iOS", deviceClass: "phone", features: [...] }`
- `supports(feature)`
- `getPreferredLanguages()` → `["en"]`
- `getNetworkState()` → `{ isConstrained: false, isExpensive: false }`

---

## Crypto

`Crypto` is backed by `java.security.MessageDigest` and `javax.crypto.Cipher`:
- `Crypto.md5(data: Uint8Array | string): Uint8Array`
- `Crypto.sha256(data: Uint8Array | string): Uint8Array`
- `Crypto.aesDecrypt(data: Uint8Array, key: Uint8Array, iv: Uint8Array): Uint8Array` (AES/CBC/PKCS5Padding)
- `Crypto.xorKeystream(data: Uint8Array, options)`: Supports `"lcg"` and `"xorshift32"` PRNGs with `seed`, `length`, `byte` (`"high"` | `"low"`), `multiplier`, and `increment`.

In addition, `require("crypto-js")` is shimmed (`AES.decrypt` including OpenSSL `Salted__` / `EVP_BytesToKey`, `MD5`, `SHA256`, `enc.Utf8`, `enc.Base64`, `enc.Hex`) alongside `require("cheerio")`, `require("moment")`, and `require("he")`.
