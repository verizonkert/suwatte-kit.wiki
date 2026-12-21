All data types are defined in `SuwatteModels.kt` (plus `SuwatteWebViewResponse` in `SuwatteWebViewBridge.kt` and `SuwatteDownloadTask` / `SuwatteDownloadTaskState` in `SuwatteDownloadQueue.kt`).

---

## Quick Map of Models

| Group | Models |
| :--- | :--- |
| **Repositories & Installs** | `SuwatteCatalog`, `SuwatteCatalogSource`, `SuwatteInstalledExtension`, `SuwatteExtensionUpdate`, `SuwatteValidationResult`, `SuwatteSourceConfiguration`, `SuwatteSetupState` |
| **Home & Lists** | `SuwatteHomePage`, `SuwatteHomePageFeed`, `SuwatteItemListRequest`, `SuwattePagedItemList`, `SuwatteItem`, `SuwatteItemPageResponse`, `SuwatteItemPageSection` |
| **Search & Filters** | `SuwatteSearchRequest`, `SuwatteFilterValue`, `SuwatteSearchFilter`, `SuwatteFilterKind`, `SuwatteLabeledOption`, `SuwatteSortOptions`, `SuwatteSortSelection`, `SuwatteSearchScopes`, `SuwatteSearchScope`, `SuwatteSearchOptions` |
| **Title Details** | `SuwatteContent`, `SuwatteContentRating`, `SuwatteContentStatus`, `SuwatteContentType`, `SuwatteReadingMode`, `SuwatteTag`, `SuwatteTagSection`, `SuwatteCredit`, `SuwatteStatistics`, `SuwatteWebLink`, `SuwatteItemCollection` |
| **Chapters & Reading** | `SuwatteChapter`, `SuwatteChapterProvider`, `SuwatteChapterPage`, `SuwatteChapterText`, `SuwatteResolvedImageRequest` |
| **Downloads** | `SuwatteDownloadStatus`, `SuwatteDownloadTask`, `SuwatteDownloadTaskState` |

---

## Repository & Extension Models

- **`SuwatteCatalog`**: `catalogVersion`, `generatedAt`, `listName`, `baseUrl`, `sources`, plus helper `supportedSources(allowWebView)`.
- **`SuwatteCatalogSource`**: `id`, `name`, `version`, `website`, `languages`, `rating`, `thumbnail`, `thumbnailUrl`, `path`, `scriptUrl`, `variantId`, `sourceId`, `environment`, `capabilities`, `config`, `repoBaseUrl`, plus helper `isSupported(allowWebView)`.
- **`SuwatteInstalledExtension`**: `source`, `scriptFile` (`source.stt`), `installedAtMillis`, `sha256`.
- **`SuwatteExtensionUpdate`**: `installed`, `remote`.
- **`SuwatteValidationResult`**: `isValid`, `errors`, `warnings`, `sha256`.
- **`SuwatteSourceConfiguration`**: `imageReferer`, `endpoint`, `useClientForImageRequests`, `urlHosts`.
- **`SuwatteSetupState`**: `ready`, `message`.

---

## Search & Filter Models

- **`SuwatteFilterKind`**: `TOGGLE` (switch), `PICKER` (single choice), `SELECT` (multi-select with optional `exclude`), `TEXT` (text input).
- **`SuwatteFilterValue`** (what you pass into `SuwatteSearchRequest.filters`):
  - `SuwatteFilterValue.Toggle(value: Boolean)`
  - `SuwatteFilterValue.Picker(optionId: String)`
  - `SuwatteFilterValue.Select(include: List<String>, exclude: List<String>)`
  - `SuwatteFilterValue.Text(value: String)`
- **`SuwatteSortSelection`**: `key: String`, `ascending: Boolean?`.

---

## Content, Chapter & Page Models

### Enums
- **`SuwatteContentRating`**: `EVERYONE(0)`, `SUGGESTIVE(1)`, `MATURE(2)`, `UNKNOWN(3)`
- **`SuwatteContentStatus`**: `UNKNOWN(0)`, `ONGOING(1)`, `COMPLETED(2)`, `CANCELLED(3)`, `HIATUS(4)`
- **`SuwatteContentType`**: `MANGA(0)`, `MANHUA(1)`, `MANHWA(2)`, `COMIC(3)`, `NOVEL(4)`
- **`SuwatteReadingMode`**: `PAGED_MANGA(0)`, `PAGED_COMIC(1)`, `PAGED_VERTICAL(2)`, `VERTICAL(3)`

### Core Types
- **`SuwatteItem`**: Lightweight card item (`id`, `title`, `subtitle`, `coverImage`, `bannerImage`, `webUrl`, `statistics`, `rating`, `isStandalone`, `contextJson`).
- **`SuwatteContent`**: Full title page (`title`, `coverImage`, `summary`, `status`, `contentType`, `readingMode`, `credits`, `genres`, `properties`, `chapters`, etc.).
- **`SuwatteChapter`**: `id`, `index`, `number` (`-1.0` if unknown), `volume`, `language`, `title`, `dateIso`, `webUrl`, `coverImage`, `isSpecial`, `isLocked`, `providers`, `dataJson`.
- **`SuwatteChapterPage`**: `url`, `b64` (optional Base64 image), `contextJson`.
- **`SuwatteChapterText`**: `format` (`"html"` or `"plainText"`), `body`.
- **`SuwatteResolvedImageRequest`**: `url`, `headers`.

---

## Download Models

- **`SuwatteDownloadStatus`**:
  - `Downloading(downloadedPages, totalPages, progress)`
  - `Completed(outputDir, totalPages)`
  - `Error(cause)`
- **`SuwatteDownloadTaskState`**: `QUEUED`, `DOWNLOADING`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`
- **`SuwatteDownloadTask`**: `id`, `sourceId`, `contentId`, `chapterId`, `outputDir`, `isNovel`, `state`, `downloadedPages`, `totalPages`, `progress`, `errorMessage`.
