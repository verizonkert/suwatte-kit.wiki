# 08. Source API Reference

All source methods on `SuwatteJsRuntime` are `suspend` functions and execute safely inside the runtime's QuickJS thread.

---

## Home & Discovery

### `getConfiguration(): SuwatteSourceConfiguration`
Returns source-level settings (`imageReferer`, `endpoint`, `useClientForImageRequests`, `urlHosts`), falling back to catalog config if not implemented.

### `getSetupState(): SuwatteSetupState`
Checks whether the source is ready (`ready: Boolean`, `message: String?`), e.g. whether login credentials are configured.

### `getHomePage(): SuwatteHomePage`
Returns the source's home `feeds: List<SuwatteHomePageFeed>`. Each feed references either a `list: SuwatteItemListRequest` or a custom `page: String`.

### `getItemList(request: SuwatteItemListRequest, page: Int = 1): SuwattePagedItemList`
Fetches a paged list of `SuwatteItem`s for a feed key and optional sort selection.

### `getItemPage(key: String, page: Int = 1): SuwatteItemPageResponse`
Fetches multi-section custom pages (`sections: List<SuwatteItemPageSection>`, `isLastPage: Boolean`).

### `getPageSectionItems(sectionKey: String, pageKey: String): List<SuwatteItem>`
Resolves items for a lazy section on an item page.

---

## Search

### `getSortOptions(): SuwatteSortOptions`
Returns available sort options (`options: List<SuwatteLabeledOption>`, `disableOrdering: Boolean`).

### `getSearchFilters(): List<SuwatteSearchFilter>`
Returns dynamic search filters of kind `TOGGLE`, `PICKER`, `SELECT` (with optional `exclude`), or `TEXT`.

### `getSearchScopes(): SuwatteSearchScopes?`
Returns search scopes (`defaultScopeId`, `scopes`) if the source supports scoped search, or `null`.

### `getSearchOptions(scopeId: String): SuwatteSearchOptions`
Returns filters and sort options for a specific `scopeId`.

### `getSearchResults(request: SuwatteSearchRequest, page: Int = 1): SuwattePagedItemList`
Executes search with `query`, `sort`, `filters: Map<String, SuwatteFilterValue>`, and optional `scopeId`.

### `search(query: String, page: Int = 1): SuwattePagedItemList`
Convenience wrapper for `getSearchResults(SuwatteSearchRequest(query = query), page)`.

---

## Content

### `getContent(contentId: String): SuwatteContent`
Fetches full title metadata: `title`, `coverImage`, `bannerImage`, `artworks`, `webUrl`, `rating`, `status`, `contentType`, `readingMode`, `isStandalone`, `statistics`, `credits`, `summary`, `additionalTitles`, `additionalDetails`, `genres`, `properties`, `collections`, `links`, `chapters`, and `contextJson`.

---

## Chapters

### `getChapters(contentId: String): List<SuwatteChapter>`
Fetches chapters for a title. Note: some sources return chapters directly inside `SuwatteContent.chapters`; check `content.chapters.ifEmpty { runtime.getChapters(contentId) }`.

---

## Chapter Pages

### `getChapterPages(contentId: String, chapterId: String): List<SuwatteChapterPage>`
Returns image pages (`url`, `b64`, `contextJson`) for manga/manhwa/comic chapters.

---

## Chapter Text

### `getChapterText(contentId: String, chapterId: String): SuwatteChapterText`
Returns novel chapter content (`format` — `"html"` or `"plainText"` — and `body`).

---

## Image Requests

### `resolveImageRequest(imageUrl: String, headers: Map<String, String> = emptyMap(), contextJson: String? = null): SuwatteResolvedImageRequest`
Runs `willRequestImage(req)` if implemented by the extension and injects `getConfiguration().imageReferer` as `Referer` when missing, returning the final URL and headers to pass to your image loader or downloader.
