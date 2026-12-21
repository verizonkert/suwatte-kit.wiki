# 11. Examples & Integration

## Basic Example

```kotlin
val manager = SuwatteKitManager(File("extensions/suwatte"))
val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")
val installed = manager.installFromRemote(catalog.sources.first())
val runtime = manager.getOrLoadSource(installed)

val home = runtime.getHomePage()
println("Feeds: ${home.feeds.map { it.title }}")
```

---

## Repository Integration

`SuwatteRepoParser.fetchCatalog` works with both `sources.json` and `runners.json` repositories:

```kotlin
val repos = listOf(
    "https://ld3z.github.io/suwatte-sources",
    "https://bergelmir.mantton.com/sources.json",
    "https://plehxh.github.io/mdot-suwa/",
    "https://aegir.mantton.com/"
)

val catalogs = repos.map { SuwatteRepoParser.fetchCatalog(it) }
```

---

## Search Example

```kotlin
val filters = runtime.getSearchFilters()
val sorts = runtime.getSortOptions()

val request = SuwatteSearchRequest(
    query = "Solo Leveling",
    sort = sorts.options.firstOrNull()?.let { SuwatteSortSelection(it.id, ascending = false) },
    filters = mapOf(
        // Example: select filter
        "genres" to SuwatteFilterValue.Select(include = listOf("action"))
    )
)
val results = runtime.getSearchResults(request, page = 1)
```

---

## Content Example

```kotlin
val item = results.items.first()
val content = runtime.getContent(item.id)
println("${content.title} (${content.status}) - ${content.genres.joinToString { it.title }}")
```

---

## Chapter Example

```kotlin
val chapters = content.chapters.ifEmpty { runtime.getChapters(item.id) }
val firstChapter = chapters.first()

if (content.contentType == SuwatteContentType.NOVEL) {
    val text = runtime.getChapterText(item.id, firstChapter.id)
    println("Novel format=${text.format}, length=${text.body.length}")
} else {
    val pages = runtime.getChapterPages(item.id, firstChapter.id)
    pages.forEach { page ->
        val resolved = page.url?.let { runtime.resolveImageRequest(it, contextJson = page.contextJson) }
        println("Page URL=${resolved?.url}, Headers=${resolved?.headers}")
    }
}
```

---

## Download Example

```kotlin
val downloader = SuwatteChapterDownloader()
val outDir = File("downloads/${item.id}/${firstChapter.id}")

downloader.downloadChapterPages(runtime, item.id, firstChapter.id, outDir).collect { status ->
    when (status) {
        is SuwatteDownloadStatus.Downloading -> println("Progress: ${(status.progress * 100).toInt()}%")
        is SuwatteDownloadStatus.Completed -> println("Saved ${status.totalPages} pages to ${status.outputDir}")
        is SuwatteDownloadStatus.Error -> status.cause.printStackTrace()
    }
}
```

---

## Android Integration

On Android, store extensions under `filesDir` and optionally pass an `android.webkit.WebView`-backed `SuwatteWebViewBridge`:

```kotlin
val manager = SuwatteKitManager(
    extensionsDir = File(context.filesDir, "suwatte-extensions"),
    webViewBridge = myAndroidWebViewBridge
)
```

When displaying images with Coil, pass `Referer` from `runtime.getConfiguration().imageReferer` and `User-Agent` (`SuwatteJsRuntime.DEFAULT_USER_AGENT`) in `ImageRequest.Builder`.

---

## JVM Integration

On desktop/server JVM:
- Use `SuwatteKitManager(File("extensions"))` inside `runBlocking` or a coroutine scope.
- Remember to call `manager.closeAll()` (or `runtime.close()`) before application exit so QuickJS daemon executor threads shut down cleanly.
