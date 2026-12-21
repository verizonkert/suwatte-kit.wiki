All core models live in `com.suwattekit.SuwatteModels.kt` (plus `SuwatteWebViewResponse` in `SuwatteWebViewBridge.kt` and `SuwatteDownloadTask` / `SuwatteDownloadTaskState` in `SuwatteDownloadQueue.kt`). Most models are marked `@Serializable` with `kotlinx.serialization.Serializable` for easy persistence in host applications.

---

## Model Overview

- **Source, Validation & Updates**: `SuwatteCatalog`, `SuwatteCatalogSource`, `SuwatteInstalledExtension`, `SuwatteExtensionUpdate`, `SuwatteValidationResult`, `SuwatteSourceConfiguration`, `SuwatteSetupState`
- **Home & Pages**: `SuwatteHomePage`, `SuwatteHomePageFeed`, `SuwatteItemPageResponse`, `SuwatteItemPageSection`
- **Search & Filters**: `SuwatteSearchRequest`, `SuwatteFilterValue`, `SuwatteSearchFilter`, `SuwatteFilterKind`, `SuwatteLabeledOption`, `SuwatteSortSelection`, `SuwatteSortOptions`, `SuwatteSearchScope`, `SuwatteSearchScopes`, `SuwatteSearchOptions`
- **Content & Metadata**: `SuwatteItem`, `SuwatteItemCollection`, `SuwattePagedItemList`, `SuwatteContent`, `SuwatteStatistics`, `SuwatteCredit`, `SuwatteWebLink`, `SuwatteTag`, `SuwatteTagSection`, `SuwatteContentRating`, `SuwatteContentStatus`, `SuwatteContentType`, `SuwatteReadingMode`
- **Chapters & Pages**: `SuwatteChapter`, `SuwatteChapterProvider`, `SuwatteChapterPage`, `SuwatteChapterText`
- **Requests & Downloads**: `SuwatteItemListRequest`, `SuwatteResolvedImageRequest`, `SuwatteWebViewResponse`, `SuwatteDownloadStatus`, `SuwatteDownloadTask`, `SuwatteDownloadTaskState`

---

## Source Models

### `SuwatteCatalog`
| Field / Method | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `catalogVersion` | `Int` | `2` | `2` for `sources.json`, `1` for `runners.json`. |
| `generatedAt` | `String` | `""` | ISO-8601 generation timestamp. |
| `listName` | `String` | `""` | Repository display name (falls back to host). |
| `baseUrl` | `String` | `""` | Normalized base URL without trailing slash. |
| `sources` | `List<SuwatteCatalogSource>` | `emptyList()` | Parsed catalog entries. |
| `supportedSources(allowWebView)` | `List<SuwatteCatalogSource>` | — | Filters `sources` to supported environments. |

### `SuwatteCatalogSource`
| Field / Method | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `String` | — | Unique variant/source ID (e.g. `en.ldez.mangahub`). |
| `name` | `String` | — | Display name. |
| `version` | `String` | — | Version string. |
| `website` | `String` | `""` | Target website URL. |
| `languages` | `List<String>` | `emptyList()` | BCP-47 / language codes. |
| `rating` | `SuwatteContentRating` | `UNKNOWN` | Content rating. |
| `thumbnail` | `String` | `""` | Raw thumbnail filename. |
| `thumbnailUrl` | `String` | `""` | Resolved absolute thumbnail URL. |
| `path` | `String` | `""` | Bundle path slug. |
| `scriptUrl` | `String` | `""` | Resolved `.stt` URL. |
| `variantId` | `String` | `id` | Variant identifier. |
| `sourceId` | `String` | `id` | Shared parent source ID across language variants. |
| `environment` | `String` | `"jsc"` | `"jsc"` or `"source"`. |
| `capabilities` | `List<String>` | `emptyList()` | e.g. `["novels"]`, `["signIn"]`. |
| `config` | `SuwatteSourceConfiguration?` | `null` | Optional catalog-level config. |
| `repoBaseUrl` | `String` | `""` | Origin repo base URL. |
| `isSupported(allowWebView)` | `Boolean` | — | Checks if ID, URL, and environment are supported. |

### `SuwatteInstalledExtension`
- `source: SuwatteCatalogSource`
- `scriptFile: File` (`source.stt` on disk)
- `installedAtMillis: Long`
- `sha256: String? = null`

### `SuwatteExtensionUpdate`
- `installed: SuwatteInstalledExtension`
- `remote: SuwatteCatalogSource`

### `SuwatteValidationResult`
- `isValid: Boolean`
- `errors: List<String> = emptyList()`
- `warnings: List<String> = emptyList()`
- `sha256: String = ""`

### `SuwatteSourceConfiguration`
- `imageReferer: String? = null`
- `endpoint: List<String> = emptyList()`
- `useClientForImageRequests: Boolean = false`
- `urlHosts: List<String> = emptyList()`

### `SuwatteSetupState`
- `ready: Boolean = true`
- `message: String? = null`

---

## Home Models

- `SuwatteHomePage(feeds: List<SuwatteHomePageFeed> = emptyList())`
- `SuwatteHomePageFeed(id: String, title: String, page: String? = null, list: SuwatteItemListRequest? = null)`
- `SuwatteItemPageResponse(sections: List<SuwatteItemPageSection> = emptyList(), isLastPage: Boolean = true)`
- `SuwatteItemPageSection(id: String, title: String, subtitle: String? = null, style: Int? = null, items: List<SuwatteItem> = emptyList())`

---

## Search Models

- `SuwatteFilterKind`: `TOGGLE`, `PICKER`, `SELECT`, `TEXT`
- `SuwatteSearchFilter(id, title, subtitle, kind, options, exclude)`
- `SuwatteFilterValue`: `Toggle(value)`, `Picker(optionId)`, `Select(include, exclude)`, `Text(value)`
- `SuwatteSortOptions(options, disableOrdering)` & `SuwatteSortSelection(key, ascending)`
- `SuwatteSearchScopes(defaultScopeId, scopes)`, `SuwatteSearchScope(id, title, supportsQuery, setupState)`, `SuwatteSearchOptions(filters, sortOptions)`

---

## Content Models

- `SuwatteContentRating(code)`: `EVERYONE(0)`, `SUGGESTIVE(1)`, `MATURE(2)`, `UNKNOWN(3)`
- `SuwatteContentStatus(code)`: `UNKNOWN(0)`, `ONGOING(1)`, `COMPLETED(2)`, `CANCELLED(3)`, `HIATUS(4)`
- `SuwatteContentType(code)`: `MANGA(0)`, `MANHUA(1)`, `MANHWA(2)`, `COMIC(3)`, `NOVEL(4)`
- `SuwatteReadingMode(code)`: `PAGED_MANGA(0)`, `PAGED_COMIC(1)`, `PAGED_VERTICAL(2)`, `VERTICAL(3)`
- `SuwatteItem(id, title, subtitle?, coverImage?, bannerImage?, webUrl?, statistics?, rating, isStandalone?, contextJson?)`
- `SuwattePagedItemList(total: Int? = null, isLastPage: Boolean = true, items: List<SuwatteItem> = emptyList())`
- `SuwatteContent(title, coverImage, bannerImage, artworks, webUrl, rating, status, contentType, readingMode, isStandalone, statistics, credits, summary, additionalTitles, additionalDetails, genres, properties, collections, links, chapters, contextJson)`

---

## Chapter Models

- `SuwatteChapter(id, index, number, volume, language, title, dateIso, webUrl, coverImage, isSpecial, isLocked, providers, dataJson)`
- `SuwatteChapterProvider(id, name, links)`

---

## Page Models

- `SuwatteChapterPage(url: String? = null, b64: String? = null, contextJson: String? = null)`
- `SuwatteChapterText(format: String = "html", body: String = "")`

---

## Request Models

- `SuwatteItemListRequest(key: String? = null, sort: SuwatteSortSelection? = null, disableSorting: Boolean? = null)`
- `SuwatteSearchRequest(query: String? = null, sort: SuwatteSortSelection? = null, filters: Map<String, SuwatteFilterValue> = emptyMap(), scopeId: String? = null)`
- `SuwatteResolvedImageRequest(url: String, headers: Map<String, String> = emptyMap())`
- `SuwatteWebViewResponse(status: Int, url: String, headers: Map<String, String> = emptyMap(), data: String = "")`

---

## Download Models

- `SuwatteDownloadStatus`: `Downloading(downloadedPages, totalPages, progress)`, `Completed(outputDir, totalPages)`, `Error(cause)`
- `SuwatteDownloadTaskState`: `QUEUED`, `DOWNLOADING`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`
- `SuwatteDownloadTask(id, sourceId, contentId, chapterId, outputDir, isNovel, state, downloadedPages, totalPages, progress, errorMessage)`
