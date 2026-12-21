## Repository Overview

A **Suwatte repository** is a static web folder (for example, on GitHub Pages) that lists available extensions in a JSON file and serves their `.stt` bundles and icons.

`SuwatteRepoParser` automatically handles both Suwatte repository formats:
- **Modern v7 (`sources.json`)** — `.stt` files under `sources/<path>.stt`
- **Legacy v5/v6 (`runners.json`)** — `.stt` files under `runners/<path>.stt`

---

## Fetching a Repository (`SuwatteRepoParser`)

Just pass the repository URL (with or without `/sources.json` at the end):

```kotlin
// Base URL: tries /sources.json first, then automatically falls back to /runners.json
val catalog1 = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")
val catalog2 = SuwatteRepoParser.fetchCatalog("https://plehxh.github.io/mdot-suwa/")
val catalog3 = SuwatteRepoParser.fetchCatalog("https://aegir.mantton.com/")

// Direct JSON URL also works:
val catalog4 = SuwatteRepoParser.fetchCatalog("https://bergelmir.mantton.com/sources.json")
```

If you already have the JSON text locally, you can parse it directly without network calls:

```kotlin
val catalog = SuwatteRepoParser.parseSourcesJson(jsonText, baseUrl = "https://example.com")
```

---

## Filtering Supported Sources

Some repositories include entries for environments you may not want to run (for instance, `"use webkit"` sources when your app doesn't provide a `SuwatteWebViewBridge`). Use `supportedSources`:

```kotlin
// Only HTTP-based JS sources (no WebView required)
val httpOnly = catalog.supportedSources(allowWebView = false)

// All supported sources (including WebView sources)
val allSupported = catalog.supportedSources(allowWebView = true)

// Or check a single source
if (source.isSupported(allowWebView = false)) {
    manager.installFromRemote(source)
}
```

---

## What `SuwatteRepoParser` Resolves for You

For each entry in `sources.json` or `runners.json`, `SuwatteRepoParser` builds a `SuwatteCatalogSource` with ready-to-use URLs:

| Field | `sources.json` (v7) | `runners.json` (v5/v6) |
| :--- | :--- | :--- |
| `scriptUrl` | `<baseUrl>/sources/<path>.stt` | `<baseUrl>/runners/<path>.stt` |
| `thumbnailUrl` | `<baseUrl>/assets/<thumbnail>` | `<baseUrl>/assets/<thumbnail>` |
| `languages` | From `languages` | From `supportedLanguages` |
| `rating` | `EVERYONE`, `SUGGESTIVE`, `MATURE`, `UNKNOWN` | `EVERYONE`, `SUGGESTIVE`, `MATURE`, `UNKNOWN` |

---

## Common Repository Errors

- **`IOException: HTTP 404 ...`**: The URL doesn't host `sources.json` or `runners.json`. Double-check the base URL.
- **`IOException: Empty body ...`**: The server returned an empty response.
- **`JSONException`**: The URL returned HTML (e.g., an error page) instead of JSON.
