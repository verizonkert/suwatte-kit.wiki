## Manager Overview

`SuwatteKitManager` is the high-level lifecycle manager for validating, installing, updating, persisting, discovering, caching, loading, and uninstalling Suwatte `.stt` extensions inside a local `java.io.File` directory.

---

## SuwatteKitManager

```kotlin
class SuwatteKitManager(
    private val extensionsDir: File,
    private val httpClient: OkHttpClient = SuwatteJsRuntime.defaultHttpClient,
    private val isSafeModeEnabled: Boolean = false,
    private val webViewBridge: SuwatteWebViewBridge? = null,
    private val persistStores: Boolean = true,
    private val storeProvider: SuwatteStoreProvider? = null,
    private val callTimeoutMs: Long = SuwatteJsRuntime.DEFAULT_CALL_TIMEOUT_MS
)
```

Also exposes `val resourceCache: SuwatteResourceCache` rooted at `<extensionsDir>/cache` for TTL-based metadata/HTTP caching.

---

## Installing Extensions

### Validation (`SuwatteExtensionValidator`)
Before writing to disk, both `installFromRemote` and `installFromScript` run `SuwatteExtensionValidator.validateScript(...)`:
- Checks `source.id` is non-blank and `scriptContent` is non-empty and within the 16 MB limit.
- Computes the lowercase hex **SHA-256** digest and verifies `expectedSha256` if provided.
- Optionally runs a **QuickJS bootstrap dry-run** (`verifyRuntimeBootstrap = true`).
- Throws `SuwatteValidationException` if validation fails.

### From a Remote Catalog (`installFromRemote`)
```kotlin
suspend fun installFromRemote(
    source: SuwatteCatalogSource,
    expectedSha256: String? = null,
    verifyRuntimeBootstrap: Boolean = false
): SuwatteInstalledExtension
```

### From a Script String (`installFromScript`)
```kotlin
fun installFromScript(
    source: SuwatteCatalogSource,
    scriptContent: String,
    expectedSha256: String? = null,
    verifyRuntimeBootstrap: Boolean = false
): SuwatteInstalledExtension
```

### Updates & Integrity
- `isUpdateAvailable(installed, remote): Boolean` — Compares dotted/numeric versions via `SuwatteExtensionValidator.compareVersions`.
- `checkForUpdates(catalog): List<SuwatteExtensionUpdate>` — Returns all installed extensions that have a newer version in `catalog`.
- `updateFromRemote(remote, expectedSha256?, verifyRuntimeBootstrap?)` — Updates the `.stt` bundle while preserving `ObjectStore` / `SecureStore` data.
- `installOrUpdate(source, expectedSha256?, verifyRuntimeBootstrap?)` — Installs if missing, or updates if a newer version exists.
- `verifyIntegrity(installed): Boolean` — Verifies the on-disk `.stt` file exists, is non-empty, and matches its recorded `source.sha256`.

---

## Loading Extensions

```kotlin
// Load from a SuwatteInstalledExtension descriptor
fun getOrLoadSource(installed: SuwatteInstalledExtension): SuwatteJsRuntime

// Load by sourceId (searches listInstalled() if not yet cached; returns null if not found)
fun getOrLoadSource(sourceId: String): SuwatteJsRuntime?
```

`getOrLoadSource` uses `runtimeCache.computeIfAbsent(installed.source.id)` and passes the configured `objectStore`, `secureStore`, `webViewBridge`, and `callTimeoutMs`.

---

## Listing Extensions

```kotlin
fun listInstalled(): List<SuwatteInstalledExtension>
```

Scans `extensionsDir` (skipping the `cache` directory) for subdirectories containing `metadata.json` and `source.stt`, reads optional `source.sha256`, and returns entries sorted alphabetically by `source.name.lowercase()`.

---

## Uninstalling Extensions

```kotlin
fun uninstall(sourceId: String): Boolean
```

1. Removes and closes the cached `SuwatteJsRuntime`.
2. Clears persistent/in-memory `ObjectStore` and `SecureStore` data (`resolvedStoreProvider?.clearStores(sourceId)`).
3. Recursively deletes `extensionDir(sourceId)`.

Call `manager.closeAll()` on app shutdown to release all QuickJS VM threads.

---

## Extension Cache

`SuwatteKitManager` maintains:
- `runtimeCache: ConcurrentHashMap<String, SuwatteJsRuntime>`
- Persistent `DiskSuwatteStoreProvider` (or in-memory `ConcurrentHashMap`s if `persistStores = false` and no custom `storeProvider` is given)
- `resourceCache: SuwatteResourceCache` (TTL disk cache + `createHttpCache()` for OkHttp)

---

## Storage Directory

```
<extensionsDir>/
├── .suwatte_keystore               # Auto-generated 256-bit AES master key (when persistStores = true)
├── cache/                          # SuwatteResourceCache + optional OkHttp HTTP cache
└── en.ldez.mangahub/
    ├── metadata.json               # Serialized SuwatteCatalogSource
    ├── source.stt                  # Downloaded JavaScript bundle
    ├── source.sha256               # Recorded SHA-256 checksum
    ├── object_store.json           # Persisted ObjectStore key-value pairs
    └── secure_store.enc            # AES-256-GCM encrypted SecureStore
```
