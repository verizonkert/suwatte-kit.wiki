## Basic Example

```kotlin
import com.suwattekit.SuwatteKitManager
import com.suwattekit.SuwatteRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    val manager = SuwatteKitManager(File("extensions/suwatte"))
    try {
        val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")
        val supported = catalog.supportedSources(allowWebView = false)
        val installed = manager.installOrUpdate(supported.first(), verifyRuntimeBootstrap = true)
        val runtime = manager.getOrLoadSource(installed)

        val home = runtime.getHomePage()
        home.feeds.forEach { feed ->
            println("Feed: ${feed.title} (id=${feed.id})")
        }
    } finally {
        manager.closeAll()
    }
}
```

---

## Repository Integration

`SuwatteRepoParser.fetchCatalog` supports `sources.json` (v7) and `runners.json` (v5/v6) transparently, and `checkForUpdates` detects newer versions:

```kotlin
val repoUrls = listOf(
    "https://ld3z.github.io/suwatte-sources",
    "https://bergelmir.mantton.com/sources.json",
    "https://plehxh.github.io/mdot-suwa/",
    "https://aegir.mantton.com/"
)

val catalogs = repoUrls.mapNotNull { url ->
    runCatching { SuwatteRepoParser.fetchCatalog(url) }.getOrNull()
}

catalogs.forEach { cat ->
    val updates = manager.checkForUpdates(cat)
    println("${cat.listName}: ${cat.supportedSources().size} supported, ${updates.size} updates available")
}
```

---

## Search Example

```kotlin
val filters = runtime.getSearchFilters()
val sorts = runtime.getSortOptions()

val filterValues = buildMap {
    filters.firstOrNull { it.kind == SuwatteFilterKind.TOGGLE }?.let { f ->
        put(f.id, SuwatteFilterValue.Toggle(true))
    }
    filters.firstOrNull { it.kind == SuwatteFilterKind.SELECT && it.options.isNotEmpty() }?.let { f ->
        put(f.id, SuwatteFilterValue.Select(include = listOf(f.options.first().id)))
    }
}

val page1 = runtime.getSearchResults(
    request = SuwatteSearchRequest(
        query = "Solo",
        sort = sorts.options.firstOrNull()?.let { SuwatteSortSelection(it.id, ascending = false) },
        filters = filterValues
    ),
    page = 1
)
```

---

## Content Example

```kotlin
val item = page1.items.first()
val content = runtime.getContent(item.id)

println("Title: ${content.title}")
println("Type: ${content.contentType}, Status: ${content.status}")
println("Genres: ${content.genres.joinToString { it.title }}")
println("Summary: ${content.summary}")
```

---

## Chapter Example

```kotlin
val chapters = content.chapters.ifEmpty { runtime.getChapters(item.id) }
val chapter = chapters.first()

if (content.contentType == SuwatteContentType.NOVEL) {
    val text = runtime.getChapterText(item.id, chapter.id)
    println("Novel (${text.format}): ${text.body.take(200)}...")
} else {
    val pages = runtime.getChapterPages(item.id, chapter.id)
    println("Chapter has ${pages.size} pages")
    pages.forEachIndexed { idx, p ->
        val resolved = p.url?.let { runtime.resolveImageRequest(it, contextJson = p.contextJson) }
        println("Page ${idx + 1}: ${resolved?.url} headers=${resolved?.headers}")
    }
}
```

---

## Download Example

### Single Chapter (with Resume)
```kotlin
val downloader = SuwatteChapterDownloader()
val outDir = File("downloads/${runtime.sourceInfo.id}/${item.id}/${chapter.id}")

val flow = if (content.contentType == SuwatteContentType.NOVEL) {
    downloader.downloadChapterText(runtime, item.id, chapter.id, outDir)
} else {
    downloader.downloadChapterPages(runtime, item.id, chapter.id, outDir, resume = true)
}

flow.collect { status ->
    when (status) {
        is SuwatteDownloadStatus.Downloading ->
            println("Downloading ${status.downloadedPages}/${status.totalPages} (${(status.progress * 100).toInt()}%)")
        is SuwatteDownloadStatus.Completed ->
            println("Saved ${status.totalPages} files to ${status.outputDir.absolutePath}")
        is SuwatteDownloadStatus.Error ->
            println("Failed: ${status.cause.message}")
    }
}
```

### Multi-Chapter Queue
```kotlin
val queue = SuwatteDownloadQueue(maxConcurrentDownloads = 2)
chapters.take(5).forEach { ch ->
    queue.enqueue(
        runtime = runtime,
        contentId = item.id,
        chapterId = ch.id,
        outputDir = File("downloads/${runtime.sourceInfo.id}/${item.id}/${ch.id}"),
        isNovel = content.contentType == SuwatteContentType.NOVEL
    )
}
```

---

## Android Integration

### 1. Manager, Persistent Stores & WebView Bridge
```kotlin
val webViewBridge = AndroidWebViewBridge(applicationContext) // implements SuwatteWebViewBridge
val manager = SuwatteKitManager(
    extensionsDir = File(filesDir, "suwatte-extensions"),
    webViewBridge = webViewBridge,
    persistStores = true,
    callTimeoutMs = 30_000L
)
```

### 2. Coil Image Loading with `Referer` & `User-Agent`
```kotlin
val request = ImageRequest.Builder(context)
    .data(imageUrl)
    .addHeader("User-Agent", SuwatteJsRuntime.DEFAULT_USER_AGENT)
    .apply {
        if (!referer.isNullOrBlank()) {
            addHeader("Referer", referer)
        }
    }
    .build()
```

---

## JVM Integration

- Use `Executors` or `Dispatchers.IO` with `runBlocking` for CLI/desktop tools.
- Pass `manager.resourceCache.createHttpCache()` to `OkHttpClient.Builder().cache(...)` for HTTP response caching.
- Always invoke `queue.close()` and `manager.closeAll()` (or `runtime.close()`) before exiting so QuickJS daemon threads and WebView resources are cleanly released.
