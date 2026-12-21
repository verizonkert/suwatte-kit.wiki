## Basic Usage Examples

```kotlin
import com.suwattekit.*
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    val manager = SuwatteKitManager(File("extensions/suwatte"))
    try {
        val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")
        val source = catalog.supportedSources(allowWebView = false).first()
        val installed = manager.installOrUpdate(source, verifyRuntimeBootstrap = true)
        val runtime = manager.getOrLoadSource(installed)

        val home = runtime.getHomePage()
        val feed = home.feeds.first()
        val items = runtime.getItemList(feed.list ?: SuwatteItemListRequest(key = feed.id), page = 1)
        println("Loaded ${items.items.size} items from ${feed.title}")
    } finally {
        manager.closeAll()
    }
}
```

---

## Search Example

```kotlin
val sorts = runtime.getSortOptions()
val filters = runtime.getSearchFilters()

val page1 = runtime.getSearchResults(
    request = SuwatteSearchRequest(
        query = "Solo Leveling",
        sort = sorts.options.firstOrNull()?.let { SuwatteSortSelection(it.id, ascending = false) },
        filters = mapOf(
            "genres" to SuwatteFilterValue.Select(include = listOf("action"))
        )
    ),
    page = 1
)
```

---

## Content Retrieval Example

```kotlin
val item = page1.items.first()
val content = runtime.getContent(item.id)
val chapters = content.chapters.ifEmpty { runtime.getChapters(item.id) }
println("${content.title} (${content.status}) — ${chapters.size} chapters")
```

---

## Download Example

```kotlin
val downloader = SuwatteChapterDownloader()
val outDir = File("downloads/${item.id}/${chapters.first().id}")

downloader.downloadChapterPages(runtime, item.id, chapters.first().id, outDir, resume = true)
    .collect { status ->
        when (status) {
            is SuwatteDownloadStatus.Downloading -> println("${(status.progress * 100).toInt()}%")
            is SuwatteDownloadStatus.Completed -> println("Saved ${status.totalPages} pages")
            is SuwatteDownloadStatus.Error -> println("Error: ${status.cause.message}")
        }
    }
```

---

## Multiple Extensions Example

```kotlin
val manager = SuwatteKitManager(File("extensions/suwatte"))
val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")

val installed = catalog.supportedSources(allowWebView = false)
    .take(3)
    .map { manager.installFromRemote(it) }

installed.forEach { ext ->
    val rt = manager.getOrLoadSource(ext)
    println("${ext.source.name}: ${rt.getHomePage().feeds.size} feeds")
}
manager.closeAll()
```

---

## Custom Networking Example

```kotlin
val customHttp = OkHttpClient.Builder()
    .cache(manager.resourceCache.createHttpCache(50L * 1024L * 1024L))
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .build()

val customManager = SuwatteKitManager(
    extensionsDir = File("extensions/suwatte"),
    httpClient = customHttp
)
```

---

## Custom Storage Example

```kotlin
val inMemoryManager = SuwatteKitManager(
    extensionsDir = File("extensions/suwatte"),
    persistStores = false // or pass a custom SuwatteStoreProvider
)
```

---

## Android Integration

- Store extensions in `File(context.filesDir, "suwatte-extensions")`.
- Pass an `android.webkit.WebView`-backed `SuwatteWebViewBridge` for `"use webkit"` sources.
- In Coil, pass `User-Agent` (`SuwatteJsRuntime.DEFAULT_USER_AGENT`) and `Referer` (`runtime.getConfiguration().imageReferer`), and show a placeholder when `coverImage` is empty.

---

## JVM Integration

- Use `manager.resourceCache.createHttpCache()` for HTTP caching.
- Always call `queue.close()` and `manager.closeAll()` on exit so QuickJS daemon threads terminate cleanly.

---

## Suwatte Ecosystem & Repositories

Verified Suwatte repositories compatible with `SuwatteRepoParser`:

| Repository | URL | Format |
| :--- | :--- | :--- |
| **ldez's Sources** | `https://ld3z.github.io/suwatte-sources` | `sources.json` (v7) |
| **V7 Beta (Bergelmir)** | `https://bergelmir.mantton.com/sources.json` | `sources.json` (v7) |
| **MangaDot Source** | `https://plehxh.github.io/mdot-suwa/` | `sources.json` (v7) |
| **Mantton's List (Aegir)** | `https://aegir.mantton.com/` | `runners.json` (v5/v6) |

---

## Supported Extensions

- **Standard `"use httpclient"` (`SourcePackage`)**: Full support on Android and JVM.
- **Legacy `STTPackage.Target` (`runners.json`)**: Supported via automatic adapter + `cheerio`, `moment`, `he`, and `crypto-js` shims.
- **Novels (`capabilities: ["novels"]`)**: Supported via `getChapterText` / `downloadChapterText`.
- **`"use webkit"`**: Supported when a `SuwatteWebViewBridge` is supplied.

---

## Extension Package Examples

```js
// Modern v7 SourcePackage (.stt)
"use httpclient";
var global = globalThis, SourcePackage = (() => {
  return {
    SourceMetadata: { id: "en.ldez.mangahub", name: "MangaHub", version: 1.6 },
    SourceConfiguration: null,
    bootstrap: function() { return new MangaHub(); }
  };
})();
```

---

## Repository JSON Examples

```json
{
  "catalogVersion": 2,
  "listName": "Example Sources",
  "sources": [
    {
      "id": "en.example.source",
      "name": "Example Source",
      "version": 1.0,
      "website": "https://example.com",
      "languages": ["en"],
      "rating": 0,
      "thumbnail": "example.png",
      "path": "example",
      "environment": "jsc"
    }
  ]
}
```

---

## Troubleshooting

- **`Could not find com.github.verizonkert:suwatte-kit:0.1.0`**: Run `./gradlew publishToMavenLocal` and add `mavenLocal()` to `settings.gradle.kts`.
- **`"WebView runtime is not available"`**: Provide a `SuwatteWebViewBridge` to `SuwatteKitManager` / `SuwatteJsRuntime`.
- **`SuwatteRuntimeException` after `callTimeoutMs`**: The JS script hung; `SuwatteJsRuntime` auto-resets the VM. Increase `callTimeoutMs` if the site is just slow.
- **HTTP 403 on chapter images**: Use `runtime.resolveImageRequest(...)` or `SuwatteChapterDownloader`.
- **Blank covers on novel sources**: Text-only sites (like Archive of Our Own) have empty `coverImage`; render a placeholder icon.

---

## FAQ

**Q: Does `suwatte-kit` require Android?**
No. The core library is pure Kotlin/JVM (`kotlin("jvm")`).

**Q: Are `ObjectStore` and `SecureStore` persisted across restarts?**
Yes. By default `persistStores = true` saves `object_store.json` and AES-256-GCM encrypted `secure_store.enc`.

**Q: Does it support both `sources.json` and `runners.json`?**
Yes. `SuwatteRepoParser.fetchCatalog()` handles both automatically.
