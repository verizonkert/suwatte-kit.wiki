## Manager Overview

`SuwatteKitManager` is your main entry point for managing extensions on disk. It handles:
- Downloading and validating `.stt` extensions
- Checking for updates and verifying file integrity
- Loading and caching `SuwatteJsRuntime` instances
- Persisting `ObjectStore` and encrypted `SecureStore` data
- Uninstalling extensions and cleaning up resources

---

## Creating `SuwatteKitManager`

```kotlin
val manager = SuwatteKitManager(
    extensionsDir = File(filesDir, "suwatte-extensions"),
    httpClient = SuwatteJsRuntime.defaultHttpClient, // optional
    isSafeModeEnabled = false,                         // optional
    webViewBridge = myWebViewBridge,                   // optional ("use webkit" support)
    persistStores = true,                              // optional (persists ObjectStore & SecureStore)
    callTimeoutMs = 30_000L                            // optional (per-call JS timeout)
)
```

---

## Installing & Validating Extensions

Every install automatically runs `SuwatteExtensionValidator` (checking `source.id`, script size <= 16 MB, optional SHA-256 checksum, and optional QuickJS bootstrap dry-run). If validation fails, it throws `SuwatteValidationException`.

### Install from a Repository Catalog
```kotlin
val installed = manager.installFromRemote(
    source = catalog.sources.first(),
    expectedSha256 = null,           // optional checksum verification
    verifyRuntimeBootstrap = true    // optional dry-run in QuickJS before saving
)
```

### Install from a Local `.stt` String
```kotlin
val installed = manager.installFromScript(
    source = mySourceMetadata,
    scriptContent = sttFile.readText()
)
```

---

## Checking for Updates & Integrity

```kotlin
// 1. Find all installed extensions that have a newer version in the catalog
val updates = manager.checkForUpdates(catalog)
updates.forEach { update ->
    println("${update.installed.source.name}: ${update.installed.source.version} -> ${update.remote.version}")
    manager.updateFromRemote(update.remote) // preserves ObjectStore & SecureStore!
}

// 2. Or install-or-update in one call
val latest = manager.installOrUpdate(source)

// 3. Verify an installed .stt file hasn't been corrupted or deleted
val isIntact = manager.verifyIntegrity(installed)
```

---

## Loading & Listing Extensions

```kotlin
// List all locally installed extensions (sorted A-Z by name)
val installedList = manager.listInstalled()

// Load (or reuse cached) SuwatteJsRuntime
val runtime = manager.getOrLoadSource(installedList.first())

// Or load directly by sourceId (returns null if not installed)
val runtimeById = manager.getOrLoadSource("en.ldez.mangahub")
```

---

## Uninstalling & Cleanup

```kotlin
// Uninstall a single extension (closes VM, clears stores, deletes folder)
val removed = manager.uninstall("en.ldez.mangahub")

// Call when your app exits to shut down all QuickJS threads
manager.closeAll()
```

---

## What Gets Saved on Disk

```
<extensionsDir>/
├── .suwatte_keystore               # Auto-generated 256-bit AES key for SecureStore
├── cache/                          # SuwatteResourceCache (TTL cache + optional OkHttp cache)
└── en.ldez.mangahub/
    ├── metadata.json               # Saved SuwatteCatalogSource
    ├── source.stt                  # Downloaded extension script
    ├── source.sha256               # Recorded SHA-256 checksum
    ├── object_store.json           # Persistent ObjectStore
    └── secure_store.enc            # AES-256-GCM encrypted SecureStore
```
