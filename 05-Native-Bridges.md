## Bridge Overview

Because QuickJS is a minimal ES2023 JavaScript engine with no built-in networking, DOM, storage, or crypto APIs, `SuwatteJsRuntime` provides a full set of native Kotlin/Java bridges inside `installHostBindings` and `RUNTIME_POLYFILLS_JS`, plus persistent disk-backed storage via `SuwatteStorage.kt`.

---

## HTTP Client

`HttpClient(config?)` implements the `@suwatte/toolchain` v7 HTTP API backed by **OkHttp**:

```ts
const client = new HttpClient({
  baseUrl: "https://api.example.com",
  headers: { Accept: "application/json" },
  params: { lang: "en" },
  timeout: 15000,
  validateStatus: (status) => status >= 200 && status < 300,
  cloudflareResolutionURL: "https://example.com"
});
```

Available methods:
- `get(url, config?)`
- `post(url, body?, config?)`
- `put(url, body?, config?)`
- `patch(url, body?, config?)`
- `delete(url, config?)`
- `head(url, config?)`
- `request(config)`

All requests serialize into JSON, cross into Kotlin `__sk_http`, execute via OkHttp on `Dispatchers.IO`, and return `{ status, url, headers, bodyB64 }` (Base64-encoded binary-safe body).

### Legacy `NetworkClient`

`NetworkClient(builder?)` is also provided for `STTPackage.Target` and v4–v6 sources:
- Accepts a `NetworkClientBuilder` (or plain object with `headers`, `cookies`, `timeout`, `statusValidator`, `requestTransformers`, `responseTransformers`).
- Exposes `get(url, cfg)`, `post(url, cfg)`, and `request(req)` returning `{ data, status, headers, request }`.
- Throws `NetworkError` when `statusValidator` (or default `200..299`) fails.

---

## HTTP Requests

`HttpRequest(input, clientConfig)` resolves:
- **URL**: Prepends `clientConfig.baseUrl` if `input.url` is relative (does not match `^https?://`).
- **Query Params**: Merges `clientConfig.params` and `input.params`; OkHttp appends scalar values and expands arrays into repeated query parameters.
- **Cookies**: Concatenates `clientConfig.cookies` and `input.cookies` into the `Cookie` header.
- **Body**:
  - `Uint8Array` → Base64-encoded (`bodyB64`) and sent as raw binary bytes.
  - `string` → Sent as UTF-8 (`bodyText`).
  - Plain JS object → Serialized with `JSON.stringify` and sets `Content-Type: application/json` if not already present.
- **User-Agent**: Automatically falls back to `SuwatteJsRuntime.DEFAULT_USER_AGENT` if no `User-Agent` header is set.

---

## HTTP Responses

`HttpResponse` wraps the raw `Uint8Array` response bytes:

| Property / Method | Type | Description |
| :--- | :--- | :--- |
| `status` | `number` | HTTP status code. |
| `url` | `string` | Final resolved URL after redirects. |
| `headers` | `HttpHeaders` | Case-insensitive response headers. |
| `request` | `HttpRequest` | The originating request object. |
| `ok` | `boolean` | `true` when `status` is `200..299`. |
| `text()` | `Promise<string>` | Decodes body as UTF-8 using `TextDecoder`. |
| `json()` | `Promise<any>` | Parses `await this.text()` with `JSON.parse`. |
| `bytes()` | `Promise<Uint8Array>` | Returns raw `Uint8Array`. |
| `arrayBuffer()` | `Promise<ArrayBuffer>` | Returns underlying `ArrayBuffer`. |
| `replaceBody(body)` | `HttpResponse` | Returns a new `HttpResponse` with replaced body. |
| `rebuild(patch)` | `HttpResponse` | Returns a new `HttpResponse` with patched `status`, `headers`, and/or `body`. |

---

## HTTP Headers

`HttpHeaders(init?)` provides case-insensitive header management:
- `get(name): string | null`
- `has(name): boolean`
- `set(name, value): void` (replaces any existing header matching case-insensitively)
- `delete(name): void`
- `entries(): [string, string][]`
- `toJSON(): Record<string, string>`

---

## Interceptors

```ts
client.interceptors.request.use(async (request) => {
  request.headers.set("Authorization", "Bearer " + token);
  return request;
});

client.interceptors.response.use(async (response) => {
  if (response.status === 401) { /* ... */ }
  return response;
});
```

Request interceptors run sequentially before `__sk_http`; response interceptors run sequentially after `__sk_http` and before `validateStatus` throws `HttpError`.

---

## ObjectStore

`ObjectStore` (`STTStore("os")`) stores JSON-serialized values. When managed by `SuwatteKitManager` with `persistStores = true` (the default), `DiskSuwatteStoreProvider` automatically persists entries atomically to `<extensionsDir>/<sourceId>/object_store.json` on every write.

Available JS methods:
- `await ObjectStore.get(key)` → `unknown | null`
- `await ObjectStore.set(key, value)` → `void`
- `await ObjectStore.remove(key)` → `void`
- Typed assertions: `string(key)`, `boolean(key)`, `number(key)`, `stringArray(key)`, `object(key)`.

---

## SecureStore

`SecureStore` (`STTStore("ss")`) provides the identical `STTStore` API separated from `ObjectStore` for auth tokens and credentials.

When `persistStores = true`, `DiskSuwatteStoreProvider` encrypts `secure_store.enc` per extension using **AES-256-GCM** (`AES/GCM/NoPadding`, 12-byte random IV, 128-bit auth tag) with a 256-bit key stored in `<extensionsDir>/.suwatte_keystore` (or a custom `SecretKey` passed to `DiskSuwatteStoreProvider`).

You can also plug in your own `SuwatteStoreProvider` implementation (e.g., Android Keystore-backed `EncryptedSharedPreferences`).

---

## Application

`globalThis.Application` implements `STTApplication`:
- `getContentIntent()` → `{ isSafeModeEnabled: boolean }`
- `getAppInfo()` → `{ version: "7.2.1", build: 12, platform: "iOS", deviceClass: "phone", features: ["contentIntent", "setupState", "searchScopes", "appInfo", "preferredLanguages", "networkState", "sourceErrors"] }`
- `supports(feature)` → `Promise<boolean>`
- `getPreferredLanguages()` → `["en"]`
- `getNetworkState()` → `{ isConstrained: false, isExpensive: false }`

---

## Crypto

### Native `globalThis.Crypto`

| Method | Implementation |
| :--- | :--- |
| `Crypto.md5(data)` | `MessageDigest.getInstance("MD5")` |
| `Crypto.sha256(data)` | `MessageDigest.getInstance("SHA-256")` |
| `Crypto.aesDecrypt(data, key, iv)` | `Cipher.getInstance("AES/CBC/PKCS5Padding")` |
| `Crypto.xorKeystream(data, options)` | Native 32-bit `"lcg"` (`state = state * multiplier + increment`) and `"xorshift32"` (13/17/5) PRNG XOR keystream |

### `require("crypto-js")` Shim

Supports legacy and modern bundles that import `crypto-js`:
- `CryptoJS.MD5(data)` & `CryptoJS.SHA256(data)`
- `CryptoJS.AES.decrypt(cipherInput, keyInput, cfg)` — supports both raw key/IV `WordArray`s and passphrase strings with OpenSSL `Salted__` header + `EVP_BytesToKey` (MD5 32-byte key + 16-byte IV).
- `CryptoJS.enc.Utf8`, `CryptoJS.enc.Base64`, `CryptoJS.enc.Hex` (`parse` and `stringify`).

### Additional Built-in Shims

- `JsoupCheerioBridge` (`globalThis.cheerio` & `require("cheerio")`): `load`, `find`, `filter`, `not`, `closest`, `parent`, `parents`, `children`, `next`, `prev`, `siblings`, `text`, `html`, `attr`, `hasClass`, `is`, `eq`, `first`, `last`, `each`, `map`, `toArray`.
- `require("moment")`: Lightweight date parsing/arithmetic (`isValid`, `toDate`, `valueOf`, `unix`, `toISOString`, `format`, `add`, `subtract`, `moment.utc`, `moment.unix`).
- `require("he")`: `decode` / `unescape` backed by `org.jsoup.parser.Parser.unescapeEntities`.
- `globalThis.WebView`: Exposed when `SuwatteWebViewBridge` is provided (`load`, `evaluate`, `request`, `invalidate`).
