## Repository Overview

Suwatte extension repositories are static web directories (often hosted on GitHub Pages or CDNs) containing a JSON index (`sources.json` or `runners.json`), compiled `.stt` files, and source icons. `SuwatteRepoParser` fetches and normalizes both formats into a single `SuwatteCatalog` model.

---

## Repository Structure

### Modern v7 Format (`sources.json`)
```
https://ld3z.github.io/suwatte-sources/
├── sources.json
├── sources/
│   ├── mangahub.stt
│   └── ...
└── assets/
    ├── mangahub.jxl
    └── ...
```

### Legacy v5/v6 Format (`runners.json`)
```
https://aegir.mantton.com/
├── runners.json
├── runners/
│   ├── asurascans.stt
│   └── ...
└── assets/
    ├── asurascan.png
    └── ...
```

---

## `sources.json`

Example `sources.json` payload:

```json
{
  "catalogVersion": 2,
  "generatedAt": "2026-12-16T15:54:54.056Z",
  "listName": "ldez's Sources",
  "sources": [
    {
      "id": "en.ldez.mangahub",
      "name": "MangaHub",
      "version": 1.6,
      "website": "https://mangahub.io",
      "languages": ["en"],
      "rating": 2,
      "thumbnail": "mangahub.jxl",
      "path": "mangahub",
      "variantId": "en.ldez.mangahub",
      "sourceId": "mangahub",
      "environment": "jsc",
      "capabilities": ["novels"],
      "config": {
        "imageReferer": "https://mangahub.io/",
        "useClientForImageRequests": true
      }
    }
  ]
}
```

---

## SuwatteRepoParser

```kotlin
object SuwatteRepoParser {
    val defaultHttpClient: OkHttpClient

    suspend fun fetchCatalog(
        repoUrl: String,
        httpClient: OkHttpClient = defaultHttpClient
    ): SuwatteCatalog

    fun parseSourcesJson(
        jsonText: String,
        baseUrl: String = ""
    ): SuwatteCatalog
}
```

---

## Fetching Repositories

`fetchCatalog(repoUrl)` handles both base URLs and direct `.json` URLs:

1. If `repoUrl` ends with `.json` (case-insensitive):
   - Fetches that exact URL.
   - Uses `trimmed.substringBeforeLast('/')` as `baseUrl`.
2. If `repoUrl` is a base URL (e.g. `https://plehxh.github.io/mdot-suwa/` or `https://aegir.mantton.com`):
   - Tries `<baseUrl>/sources.json` first.
   - If that fails (e.g., HTTP 404 on a legacy repo), automatically falls back to `<baseUrl>/runners.json`.

### Filtering Supported Sources

Use `SuwatteCatalog.supportedSources(allowWebView: Boolean = true)` or `SuwatteCatalogSource.isSupported(allowWebView: Boolean = true)` to filter catalog entries to environments supported by `suwatte-kit` (`""`, `"jsc"`, `"source"`, `"js"`, and `"webkit"` / `"webview"` / `"browser"` when `allowWebView = true`).

---

## Source Metadata

Resolution rules applied by `SuwatteRepoParser`:

| Field | `sources.json` Resolution | `runners.json` Resolution |
| :--- | :--- | :--- |
| `scriptUrl` | `<baseUrl>/sources/<path>.stt` | `<baseUrl>/runners/<path>.stt` |
| `thumbnailUrl` | `<baseUrl>/assets/<thumbnail>` (or direct URL if `http(s)://`) | `<baseUrl>/assets/<thumbnail>` (or direct URL if `http(s)://`) |
| `languages` | `languages` array | `supportedLanguages` (fallback `languages`) |
| `rating` | `SuwatteContentRating.fromCode(rating)` (default `3 = UNKNOWN`) | `SuwatteContentRating.fromCode(rating)` (default `3 = UNKNOWN`) |
| `version` | `obj.opt("version")?.toString()` (handles numeric `1.6` or string `"1.6.0"`) | `obj.opt("version")?.toString()` |
| `environment` | Defaults to `"jsc"` | Defaults to `"source"` |

---

## Repository Errors

| Condition | Behavior |
| :--- | :--- |
| Non-2xx HTTP status | Throws `IOException("HTTP <code> fetching <url>")` |
| Null or empty HTTP body | Throws `IOException("Empty body from <url>")` |
| Invalid JSON syntax | Throws `org.json.JSONException` |
| Source entry missing `id` | Skipped silently (`continue`) |
| Both `sources.json` and `runners.json` fail | Propagates the `IOException` from `runners.json` |
