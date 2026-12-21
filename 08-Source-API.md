Once you have a `SuwatteJsRuntime` from `manager.getOrLoadSource(...)`, you use these `suspend` methods to browse, search, view details, and read chapters.

---

## Typical Calling Order

```
1. getHomePage()  --->  getItemList(feed.list, page)  ---\
                                                          +--> getContent(id) -> getChapters(id)
2. getSearchFilters() + getSortOptions()                 /            |
         |                                                            +--> getChapterPages()  (Manga)
         +----------->  getSearchResults(req, page) ----/             +--> getChapterText()   (Novel)
```

---

## 1. Setup & Configuration

```kotlin
// Image referer, URL hosts, endpoints
val config: SuwatteSourceConfiguration = runtime.getConfiguration()

// Check if the source needs login/setup before browsing
val setup: SuwatteSetupState = runtime.getSetupState()
if (!setup.ready) {
    println("Source not ready: ${setup.message}")
}
```

---

## 2. Home Feeds & Lists

```kotlin
// Get home screen feeds (e.g. "Popular", "Latest")
val home = runtime.getHomePage()

// Load items for a feed
val feed = home.feeds.first()
if (feed.list != null) {
    val page1 = runtime.getItemList(feed.list, page = 1)
    println("Items: ${page1.items.size}, hasMore=${!page1.isLastPage}")
} else if (feed.page != null) {
    // Some sources use multi-section custom pages instead of a single list
    val itemPage = runtime.getItemPage(feed.page, page = 1)
}
```

---

## 3. Search, Sorts & Filters

```kotlin
// 1. Inspect available sorts and filters
val sorts = runtime.getSortOptions()
val filters = runtime.getSearchFilters()

// 2. Simple keyword search
val quickResults = runtime.search("Solo Leveling", page = 1)

// 3. Advanced search with sort + filters
val advancedResults = runtime.getSearchResults(
    request = SuwatteSearchRequest(
        query = "Solo",
        sort = sorts.options.firstOrNull()?.let { SuwatteSortSelection(it.id, ascending = false) },
        filters = mapOf(
            "genres" to SuwatteFilterValue.Select(include = listOf("action"), exclude = listOf("ecchi"))
        )
    ),
    page = 1
)
```

For sources with multiple search categories (scopes), call `runtime.getSearchScopes()` and `runtime.getSearchOptions(scopeId)`.

---

## 4. Content Details & Chapters

```kotlin
val content: SuwatteContent = runtime.getContent(item.id)

// IMPORTANT: Some sources return chapters inside `content.chapters`,
// while others require calling `getChapters(item.id)` separately.
val chapters: List<SuwatteChapter> = content.chapters.ifEmpty {
    runtime.getChapters(item.id)
}
```

---

## 5. Reading a Chapter (Manga vs. Novel)

Check `content.contentType` (or `sourceInfo.capabilities.contains("novels")`):

### Manga / Manhwa / Comic (`getChapterPages`)
```kotlin
val pages: List<SuwatteChapterPage> = runtime.getChapterPages(item.id, chapter.id)
```

### Novel (`getChapterText`)
```kotlin
val text: SuwatteChapterText = runtime.getChapterText(item.id, chapter.id)
// text.format is "html" or "plainText"
```

---

## 6. Resolving Image Headers (`resolveImageRequest`)

Many manga sites return **HTTP 403** if you fetch page images without the right `Referer` or custom headers. Always resolve image URLs before passing them to Coil/Glide/OkHttp:

```kotlin
val resolved = runtime.resolveImageRequest(
    imageUrl = page.url!!,
    contextJson = page.contextJson
)
// Use resolved.url and resolved.headers
```
