# 08. Source API Reference

Every method on `SuwatteJsRuntime` is a `suspend` function executed inside the VM's `Mutex` and single-thread QuickJS dispatcher.

---

## Home & Discovery

### `getConfiguration()`
```kotlin
suspend fun getConfiguration(): SuwatteSourceConfiguration
```
Calls `delegate.getConfiguration()` (or reads `SourcePackage.SourceConfiguration`), falling back to `sourceInfo.config` from the catalog.

### `getSetupState()`
```kotlin
suspend fun getSetupState(): SuwatteSetupState
```
Calls `delegate.getSetupState()`. Returns `SuwatteSetupState(ready = true)` if the extension does not implement `getSetupState`.

### `getHomePage()`
```kotlin
suspend fun getHomePage(): SuwatteHomePage
```
Calls `delegate.getHomePage()`. Returns `feeds: List<SuwatteHomePageFeed>`, where each feed provides either:
- `list: SuwatteItemListRequest` (pass to `getItemList`), or
- `page: String` (pass to `getItemPage`).

### `getItemList(request, page)`
```kotlin
suspend fun getItemList(request: SuwatteItemListRequest, page: Int = 1): SuwattePagedItemList
```
Calls `delegate.getItemList(request, page)` (or `STTPackage.Target.getDirectory` on legacy bundles). `page` is 1-indexed.

### `getItemPage(key, page)` & `getPageSectionItems(sectionKey, pageKey)`
```kotlin
suspend fun getItemPage(key: String, page: Int = 1): SuwatteItemPageResponse
suspend fun getPageSectionItems(sectionKey: String, pageKey: String): List<SuwatteItem>
```
Used by sources whose home feeds point to multi-section `page`s rather than a single `list`.

---

## Search

### `getSortOptions()`
```kotlin
suspend fun getSortOptions(): SuwatteSortOptions
```
Returns `options: List<SuwatteLabeledOption>` and `disableOrdering: Boolean`.

### `getSearchFilters()`
```kotlin
suspend fun getSearchFilters(): List<SuwatteSearchFilter>
```
Normalizes both `@suwatte/toolchain` `PropWrapper` filters (`{ select: { props } }`, `{ picker: { props } }`, `{ toggle: ... }`, `{ text: ... }`) and `{ type, props }` filters into `SuwatteFilterKind` (`TOGGLE`, `PICKER`, `SELECT`, `TEXT`).

### `getSearchScopes()` & `getSearchOptions(scopeId)`
```kotlin
suspend fun getSearchScopes(): SuwatteSearchScopes?
suspend fun getSearchOptions(scopeId: String): SuwatteSearchOptions
```
For sources that support multiple search scopes (e.g., series vs. stacks vs. authors).

### `getSearchResults(request, page)` & `search(query, page)`
```kotlin
suspend fun getSearchResults(request: SuwatteSearchRequest, page: Int = 1): SuwattePagedItemList
suspend fun search(query: String, page: Int = 1): SuwattePagedItemList
```
Serializes `SuwatteFilterValue` entries into the exact JS payload expected by Suwatte:
- `Toggle(v)` → `boolean`
- `Picker(id)` → `string`
- `Text(v)` → `string`
- `Select(include, exclude)` → `{ include: string[], exclude: string[] }`

---

## Content

### `getContent(contentId)`
```kotlin
suspend fun getContent(contentId: String): SuwatteContent
```
Fetches full title details: `title`, `coverImage`, `bannerImage`, `artworks`, `webUrl`, `rating`, `status`, `contentType`, `readingMode`, `isStandalone`, `statistics`, `credits`, `summary`, `additionalTitles`, `additionalDetails`, `genres`, `properties`, `collections`, `links`, `chapters`, and `contextJson`.

---

## Chapters

### `getChapters(contentId)`
```kotlin
suspend fun getChapters(contentId: String): List<SuwatteChapter>
```
Fetches the chapter list. Because some sources embed chapters inside `getContent()` and return `[]` from `getChapters()` (or vice versa), always check:
```kotlin
val chapters = content.chapters.ifEmpty { runtime.getChapters(contentId) }
```

---

## Chapter Pages

### `getChapterPages(contentId, chapterId)`
```kotlin
suspend fun getChapterPages(contentId: String, chapterId: String): List<SuwatteChapterPage>
```
Returns ordered image pages (`url`, `b64`, `contextJson`) for manga, manhwa, manhua, and comic chapters.

---

## Chapter Text

### `getChapterText(contentId, chapterId)`
```kotlin
suspend fun getChapterText(contentId: String, chapterId: String): SuwatteChapterText
```
Returns `{ format, body }` for `SuwatteContentType.NOVEL` titles (`format` is `"html"` or `"plainText"`).

---

## Image Requests

### `resolveImageRequest(imageUrl, headers, contextJson)`
```kotlin
suspend fun resolveImageRequest(
    imageUrl: String,
    headers: Map<String, String> = emptyMap(),
    contextJson: String? = null
): SuwatteResolvedImageRequest
```
1. Constructs `{ url, headers, context }` and passes it through `delegate.willRequestImage(req)` if defined.
2. Checks `delegate.getConfiguration().imageReferer` and adds `Referer` if not already present in `req.headers`.
3. Returns `SuwatteResolvedImageRequest(url, headers)`.
