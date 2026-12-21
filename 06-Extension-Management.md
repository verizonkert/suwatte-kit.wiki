# 06. Extension Management

## Manager Overview

`SuwatteKitManager` handles installing, persisting, discovering, caching, loading, and uninstalling Suwatte `.stt` extensions inside a local directory.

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

---

## Installing Extensions

### From a Remote Catalog Entry
```kotlin
val installed: SuwatteInstalledExtension = manager.installFromRemote(source)
```
Downloads `source.scriptUrl` via `httpClient` and writes the bundle and metadata to disk.

### From an Existing Script String
```kotlin
val installed: SuwatteInstalledExtension = manager.installFromScript(source, scriptContent)
```
Useful when loading `.stt` files from bundled app assets, local file pickers, or tests. Installing an extension automatically closes and evicts any previously cached runtime for `source.id`.

---

## Loading Extensions

```kotlin
// From a SuwatteInstalledExtension
val runtime: SuwatteJsRuntime = manager.getOrLoadSource(installed)

// By sourceId (returns null if not installed)
val runtimeById: SuwatteJsRuntime? = manager.getOrLoadSource("en.ldez.mangahub")
```

Runtimes are cached in memory per `sourceId` and share `objectStore` and `secureStore` maps across reloads within the same manager instance.

---

## Listing Extensions

```kotlin
val installedList: List<SuwatteInstalledExtension> = manager.listInstalled()
```

Scans `extensionsDir` for valid subdirectories containing both `metadata.json` and `source.stt`, returning them sorted alphabetically by `source.name`.

---

## Uninstalling Extensions

```kotlin
val removed: Boolean = manager.uninstall("en.ldez.mangahub")
```

Closes any active `SuwatteJsRuntime` for the source, clears its in-memory stores, and recursively deletes its extension directory. Call `manager.closeAll()` on app shutdown to release all QuickJS VM threads.

---

## Extension Cache

`SuwatteKitManager` maintains:
- `runtimeCache: ConcurrentHashMap<String, SuwatteJsRuntime>`
- `objectStores: ConcurrentHashMap<String, ConcurrentHashMap<String, String>>`
- `secureStores: ConcurrentHashMap<String, ConcurrentHashMap<String, String>>`

---

## Storage Directory

Each installed extension is stored in a sanitized subdirectory (`[^a-zA-Z0-9._-]` replaced with `_`):

```
<extensionsDir>/
└── en.ldez.mangahub/
    ├── metadata.json   # Serialized SuwatteCatalogSource
    └── source.stt      # Downloaded JavaScript bundle
```
