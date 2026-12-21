# 10. Models & Data Structures

All core models live in `com.suwattekit.SuwatteModels.kt` (and `SuwatteWebViewResponse` in `SuwatteWebViewBridge.kt`). Most models are marked `@Serializable` with `kotlinx.serialization.Serializable` for easy persistence in host applications.

---

## Model Overview

- **Source & Catalog**: `SuwatteCatalog`, `SuwatteCatalogSource`, `SuwatteInstalledExtension`, `SuwatteSourceConfiguration`, `SuwatteSetupState`
- **Home & Pages**: `SuwatteHomePage`, `SuwatteHomePageFeed`, `SuwatteItemPageResponse`, `SuwatteItemPageSection`
- **Search & Filters**: `SuwatteSearchRequest`, `SuwatteFilterValue`, `SuwatteSearchFilter`, `SuwatteFilterKind`, `SuwatteLabeledOption`, `SuwatteSortSelection`, `SuwatteSortOptions`, `SuwatteSearchScope`, `SuwatteSearchScopes`, `SuwatteSearchOptions`
- **Content & Metadata**: `SuwatteItem`, `SuwatteItemCollection`, `SuwattePagedItemList`, `SuwatteContent`, `SuwatteStatistics`, `SuwatteCredit`, `SuwatteWebLink`, `SuwatteTag`, `SuwatteTagSection`, `SuwatteContentRating`, `SuwatteContentStatus`, `SuwatteContentType`, `SuwatteReadingMode`
- **Chapters & Pages**: `SuwatteChapter`, `SuwatteChapterProvider`, `SuwatteChapterPage`, `SuwatteChapterText`
- **Requests & Downloads**: `SuwatteItemListRequest`, `SuwatteResolvedImageRequest`, `SuwatteWebViewResponse`, `SuwatteDownloadStatus`

---

## Source Models

### `SuwatteCatalog`
| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `catalogVersion` | `Int` | `2` | `2` for `sources.json`, `1` for `runners.json`. |
| `generatedAt` | `String` | `""` | ISO-8601 generation timestamp. |
| `listName` | `String` | `""` | Repository display name (falls back to host). |
| `baseUrl` | `String` | `""` | Normalized base URL without trailing slash. |
| `sources` | `List<SuwatteCatalogSource>` | `emptyList()` | Parsed catalog entries. |

### `SuwatteCatalogSource`
| Field | Type | Default | Description |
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

### `SuwatteInstalledExtension`
- `source: SuwatteCatalogSource`
- `scriptFile: File` (`source.stt` on disk)
- `installedAtMillis: Long`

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

### `SuwatteHomePage` & `SuwatteHomePageFeed`
- `SuwatteHomePage(feeds: List<SuwatteHomePageFeed> = emptyList())`
- `SuwatteHomePageFeed(id: String, title: String, page: String? = null, list: SuwatteItemListRequest? = null)`

### `SuwatteItemPageResponse` & `SuwatteItemPageSection`
- `SuwatteItemPageResponse(sections: List<SuwatteItemPageSection> = emptyList(), isLastPage: Boolean = true)`
- `SuwatteItemPageSection(id: String, title: String, subtitle: String? = null, style: Int? = null, items: List<SuwatteItem> = emptyList())`

---

## Search Models

### `SuwatteFilterKind`
`TOGGLE`, `PICKER`, `SELECT`, `TEXT`

### `SuwatteSearchFilter`
- `id: String`, `title: String`, `subtitle: String? = null`
- `kind: SuwatteFilterKind`
- `options: List<SuwatteLabeledOption> = emptyList()`
- `exclude: Boolean = false`

### `SuwatteFilterValue` (Sealed Class)
- `SuwatteFilterValue.Toggle(val value: Boolean)`
- `SuwatteFilterValue.Picker(val optionId: String)`
- `SuwatteFilterValue.Select(val include: List<String> = emptyList(), val exclude: List<String> = emptyList())`
- `SuwatteFilterValue.Text(val value: String)`

### `SuwatteSortOptions` & `SuwatteSortSelection`
- `SuwatteSortOptions(options: List<SuwatteLabeledOption> = emptyList(), disableOrdering: Boolean = false)`
- `SuwatteSortSelection(key: String, ascending: Boolean? = null)`

### `SuwatteSearchScopes`, `SuwatteSearchScope`, `SuwatteSearchOptions`
- `SuwatteSearchScopes(defaultScopeId: String, scopes: List<SuwatteSearchScope> = emptyList())`
- `SuwatteSearchScope(id: String, title: String, supportsQuery: Boolean = true, setupState: SuwatteSetupState? = null)`
- `SuwatteSearchOptions(filters: List<SuwatteSearchFilter> = emptyList(), sortOptions: SuwatteSortOptions? = null)`

---

## Content Models

### Enums
- `SuwatteContentRating(code)`: `EVERYONE(0)`, `SUGGESTIVE(1)`, `MATURE(2)`, `UNKNOWN(3)`
- `SuwatteContentStatus(code)`: `UNKNOWN(0)`, `ONGOING(1)`, `COMPLETED(2)`, `CANCELLED(3)`, `HIATUS(4)`
- `SuwatteContentType(code)`: `MANGA(0)`, `MANHUA(1)`, `MANHWA(2)`, `COMIC(3)`, `NOVEL(4)`
- `SuwatteReadingMode(code)`: `PAGED_MANGA(0)`, `PAGED_COMIC(1)`, `PAGED_VERTICAL(2)`, `VERTICAL(3)`

### `SuwatteItem` & `SuwattePagedItemList`
- `SuwatteItem(id, title, subtitle?, coverImage?, bannerImage?, webUrl?, statistics?, rating, isStandalone?, contextJson?)`
- `SuwattePagedItemList(total: Int? = null, isLastPage: Boolean = true, items: List<SuwatteItem> = emptyList())`

### `SuwatteContent`
Full title metadata including `title`, `coverImage`, `bannerImage`, `artworks`, `webUrl`, `rating`, `status`, `contentType`, `readingMode`, `isStandalone`, `statistics`, `credits`, `summary`, `additionalTitles`, `additionalDetails`, `genres`, `properties`, `collections`, `links`, `chapters`, and `contextJson`.

---

## Chapter Models

### `SuwatteChapter`
| Field | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `String` | — | Chapter identifier. |
| `index` | `Int` | `0` | 0-based order index. |
| `number` | `Double` | `-1.0` | Chapter number (`-1.0` if unknown). |
| `volume` | `Double?` | `null` | Optional volume number. |
| `language` | `String?` | `null` | Chapter language code. |
| `title` | `String?` | `null` | Chapter title. |
| `dateIso` | `String?` | `null` | ISO-8601 release date string. |
| `webUrl` | `String?` | `null` | Browser URL. |
| `coverImage` | `String?` | `null` | Optional chapter thumbnail. |
| `isSpecial` | `Boolean` | `false` | Extra/special chapter flag. |
| `isLocked` | `Boolean` | `false` | Paywall/locked chapter flag. |
| `providers` | `List<SuwatteChapterProvider>` | `emptyList()` | Scanlation/translation groups. |
| `dataJson` | `String?` | `null` | Opaque JSON context. |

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

- `SuwatteDownloadStatus.Downloading(downloadedPages: Int, totalPages: Int, progress: Float)`
- `SuwatteDownloadStatus.Completed(outputDir: File, totalPages: Int)`
- `SuwatteDownloadStatus.Error(cause: Throwable)`
