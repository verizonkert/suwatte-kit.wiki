## Manager Overview

`SuwatteKitManager` is the high-level lifecycle manager for installing, persisting, discovering, caching, loading, and uninstalling Suwatte `.stt` extensions inside a local `java.io.File` directory.

---

## SuwatteKitManager

```kotlin
class SuwatteKitManager(
    private val extensionsDir: File,
    private val httpClient: OkHttpClient = SuwatteJsRuntime.defaultHttpClient,
    private val isSafeModeEnabled: Boolean = false,
    private val webViewBridge: SuwatteWebViewBridge? = null
)
```

On initialization, `SuwatteKitManager` ensures `extensionsDir` exists (`mkdirs()`).

---

## Installing Extensions

### From a Remote Catalog (`installFromRemote`)
```kotlin
suspend fun installFromRemote(source: SuwatteCatalogSource): SuwatteInstalledExtension
```
1. Executes `SuwatteRepoParser.executeGet(source.scriptUrl, httpClient)` on `Dispatchers.IO`.
2. Delegates to `installFromScript(source, scriptContent)`.

### From a Script String (`installFromScript`)
```kotlin
fun installFromScript(
    source: SuwatteCatalogSource,
    scriptContent: String
): SuwatteInstalledExtension
```
1. Computes `extDir = extensionDir(source.id)`.
2. Writes `source.stt` (UTF-8) and `metadata.json` (pretty-printed `SuwatteCatalogSource` JSON).
3. Closes and evicts any previously cached `SuwatteJsRuntime` for `source.id` so updates take effect immediately.
4. Returns `SuwatteInstalledExtension(source, scriptFile, installedAtMillis)`.

---

## Loading Extensions

```kotlin
// Load from a SuwatteInstalledExtension descriptor
fun getOrLoadSource(installed: SuwatteInstalledExtension): SuwatteJsRuntime

// Load by sourceId (searches listInstalled() if not yet cached; returns null if not found)
fun getOrLoadSource(sourceId: String): SuwatteJsRuntime?
```

`getOrLoadSource` uses `runtimeCache.computeIfAbsent(installed.source.id)` so repeated calls return the same warm QuickJS VM without re-evaluating the `.stt` bundle.

---

## Listing Extensions

```kotlin
fun listInstalled(): List<SuwatteInstalledExtension>
```

Iterates over all subdirectories of `extensionsDir`:
- Reads `metadata.json` using `kotlinx.serialization.json.Json { ignoreUnknownKeys = true }`.
- Verifies `source.stt` exists.
- Skips corrupted or incomplete directories safely.
- Returns results sorted alphabetically by `source.name.lowercase()`.

---

## Uninstalling Extensions

```kotlin
fun uninstall(sourceId: String): Boolean
```

1. Removes and closes the cached `SuwatteJsRuntime` (if loaded).
2. Removes `objectStores[sourceId]` and `secureStores[sourceId]`.
3. Recursively deletes `extensionDir(sourceId)`.

To shut down all active runtimes when your app exits:

```kotlin
manager.closeAll()
```

---

## Extension Cache

`SuwatteKitManager` maintains three thread-safe `ConcurrentHashMap` caches:
- `runtimeCache: ConcurrentHashMap<String, SuwatteJsRuntime>` â€” One live VM per `sourceId`.
- `objectStores: ConcurrentHashMap<String, ConcurrentHashMap<String, String>>` â€” Persists `ObjectStore` data across runtime reloads in the same process.
- `secureStores: ConcurrentHashMap<String, ConcurrentHashMap<String, String>>` â€” Persists `SecureStore` data across runtime reloads in the same process.

---

## Storage Directory

Source IDs are sanitized with `sourceId.replace(Regex("[^a-zA-Z0-9._-]"), "_")`:

```
<extensionsDir>/
â”œâ”€â”€ en.ldez.mangahub/
â”‚   â”œâ”€â”€ metadata.json
â”‚   â””â”€â”€ source.stt
â”œâ”€â”€ all.mangadot.net/
â”‚   â”œâ”€â”€ metadata.json
â”‚   â””â”€â”€ source.stt
â””â”€â”€ asurascans/
    â”œâ”€â”€ metadata.json
    â””â”€â”€ source.stt
```
