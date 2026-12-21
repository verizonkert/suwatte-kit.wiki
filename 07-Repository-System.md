# 07. Repository System

## Repository Overview

Suwatte extension repositories host a JSON catalog manifest alongside compiled `.stt` bundles and optional source thumbnails. `SuwatteRepoParser` supports both modern v7 (`sources.json`) and legacy v5/v6 (`runners.json`) formats.

---

## Repository Structure

### Modern v7 (`sources.json`)
```
https://example.com/suwatte/
├── sources.json
├── sources/
│   ├── mangahub.stt
│   └── ...
└── assets/
    ├── mangahub.jxl
    └── ...
```

### Legacy v5/v6 (`runners.json`)
```
https://example.com/aegir/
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

A `sources.json` manifest contains:
- `catalogVersion`: Integer (typically `2`)
- `generatedAt`: ISO-8601 timestamp string
- `listName`: Human-readable repository name
- `sources`: Array of source/variant objects with `id`, `name`, `version`, `website`, `languages`, `rating`, `thumbnail`, `path`, `variantId`, `sourceId`, `environment`, `capabilities`, and optional `config`.

---

## SuwatteRepoParser

```kotlin
object SuwatteRepoParser {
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

`SuwatteRepoParser.fetchCatalog(repoUrl)` accepts:
- A **base URL** (e.g. `https://ld3z.github.io/suwatte-sources`, `https://plehxh.github.io/mdot-suwa/`, `https://aegir.mantton.com/`) — it tries `<baseUrl>/sources.json` first and automatically falls back to `<baseUrl>/runners.json`.
- A **direct JSON URL** (e.g. `https://bergelmir.mantton.com/sources.json`).

---

## Source Metadata

For each entry, `SuwatteRepoParser` resolves:
- `scriptUrl`: `<baseUrl>/sources/<path>.stt` (or `<baseUrl>/runners/<path>.stt` for `runners.json`)
- `thumbnailUrl`: `<baseUrl>/assets/<thumbnail>` (or uses the absolute URL if `thumbnail` already starts with `http://`/`https://`)
- `rating`: Mapped to `SuwatteContentRating` (`0 = EVERYONE`, `1 = SUGGESTIVE`, `2 = MATURE`, `3 = UNKNOWN`)
- `config`: Optional `SuwatteSourceConfiguration` (`imageReferer`, `endpoint`, `useClientForImageRequests`, `urlHosts`)

---

## Repository Errors

- **Non-2xx HTTP status**: Throws `IOException("HTTP <code> fetching <url>")`.
- **Empty body**: Throws `IOException("Empty body from <url>")`.
- **Malformed JSON**: Throws `org.json.JSONException`.
- **Entries missing `id`**: Skipped safely during parsing.
