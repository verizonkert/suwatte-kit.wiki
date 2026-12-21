# 10. Models & Data Structures

All models are defined in `com.suwattekit.SuwatteModels.kt` (plus `SuwatteWebViewResponse` in `SuwatteWebViewBridge.kt`) and use `kotlinx.serialization` where appropriate.

---

## Model Overview

| Category | Key Types |
| :--- | :--- |
| **Source** | `SuwatteCatalog`, `SuwatteCatalogSource`, `SuwatteInstalledExtension`, `SuwatteSourceConfiguration`, `SuwatteSetupState` |
| **Home** | `SuwatteHomePage`, `SuwatteHomePageFeed`, `SuwatteItemPageResponse`, `SuwatteItemPageSection` |
| **Search** | `SuwatteSearchRequest`, `SuwatteFilterValue`, `SuwatteSearchFilter`, `SuwatteFilterKind`, `SuwatteSortOptions`, `SuwatteSortSelection`, `SuwatteSearchScopes`, `SuwatteSearchScope`, `SuwatteSearchOptions` |
| **Content** | `SuwatteItem`, `SuwattePagedItemList`, `SuwatteContent`, `SuwatteTag`, `SuwatteTagSection`, `SuwatteCredit`, `SuwatteStatistics`, `SuwatteWebLink`, `SuwatteItemCollection` |
| **Chapter** | `SuwatteChapter`, `SuwatteChapterProvider` |
| **Page / Text** | `SuwatteChapterPage`, `SuwatteChapterText` |
| **Requests** | `SuwatteItemListRequest`, `SuwatteResolvedImageRequest`, `SuwatteWebViewResponse` |
| **Download** | `SuwatteDownloadStatus` |

---

## Source Models

- `SuwatteCatalog(catalogVersion, generatedAt, listName, baseUrl, sources)`
- `SuwatteCatalogSource(id, name, version, website, languages, rating, thumbnail, thumbnailUrl, path, scriptUrl, variantId, sourceId, environment, capabilities, config, repoBaseUrl)`
- `SuwatteInstalledExtension(source, scriptFile, installedAtMillis)`
- `SuwatteSourceConfiguration(imageReferer, endpoint, useClientForImageRequests, urlHosts)`
- `SuwatteSetupState(ready, message)`

---

## Home Models

- `SuwatteHomePage(feeds: List<SuwatteHomePageFeed>)`
- `SuwatteHomePageFeed(id, title, page, list)`
- `SuwatteItemPageResponse(sections: List<SuwatteItemPageSection>, isLastPage)`
- `SuwatteItemPageSection(id, title, subtitle, style, items)`

---

## Search Models

- `SuwatteFilterKind`: `TOGGLE`, `PICKER`, `SELECT`, `TEXT`
- `SuwatteSearchFilter(id, title, subtitle, kind, options, exclude)`
- `SuwatteLabeledOption(id, title)`
- `SuwatteSortSelection(key, ascending)`
- `SuwatteSortOptions(options, disableOrdering)`
- `SuwatteSearchScope(id, title, supportsQuery, setupState)`
- `SuwatteSearchScopes(defaultScopeId, scopes)`
- `SuwatteSearchOptions(filters, sortOptions)`
- `SuwatteFilterValue`:
  - `Toggle(value: Boolean)`
  - `Picker(optionId: String)`
  - `Select(include: List<String>, exclude: List<String>)`
  - `Text(value: String)`

---

## Content Models

- `SuwatteContentRating`: `EVERYONE(0)`, `SUGGESTIVE(1)`, `MATURE(2)`, `UNKNOWN(3)`
- `SuwatteContentStatus`: `UNKNOWN(0)`, `ONGOING(1)`, `COMPLETED(2)`, `CANCELLED(3)`, `HIATUS(4)`
- `SuwatteContentType`: `MANGA(0)`, `MANHUA(1)`, `MANHWA(2)`, `COMIC(3)`, `NOVEL(4)`
- `SuwatteReadingMode`: `PAGED_MANGA(0)`, `PAGED_COMIC(1)`, `PAGED_VERTICAL(2)`, `VERTICAL(3)`
- `SuwatteItem(id, title, subtitle, coverImage, bannerImage, webUrl, statistics, rating, isStandalone, contextJson)`
- `SuwattePagedItemList(total, isLastPage, items)`
- `SuwatteContent(title, coverImage, bannerImage, artworks, webUrl, rating, status, contentType, readingMode, isStandalone, statistics, credits, summary, additionalTitles, additionalDetails, genres, properties, collections, links, chapters, contextJson)`

---

## Chapter Models

- `SuwatteChapter(id, index, number, volume, language, title, dateIso, webUrl, coverImage, isSpecial, isLocked, providers, dataJson)`
- `SuwatteChapterProvider(id, name, links)`

---

## Page Models

- `SuwatteChapterPage(url, b64, contextJson)`
- `SuwatteChapterText(format, body)`

---

## Request Models

- `SuwatteItemListRequest(key, sort, disableSorting)`
- `SuwatteSearchRequest(query, sort, filters, scopeId)`
- `SuwatteResolvedImageRequest(url, headers)`
- `SuwatteWebViewResponse(status, url, headers, data)`

---

## Download Models

- `SuwatteDownloadStatus.Downloading(downloadedPages, totalPages, progress)`
- `SuwatteDownloadStatus.Completed(outputDir, totalPages)`
- `SuwatteDownloadStatus.Error(cause)`
