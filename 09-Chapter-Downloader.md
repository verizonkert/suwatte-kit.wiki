# 09. Chapter Downloader

## Downloader Overview

`SuwatteChapterDownloader` provides reactive, coroutine-Flow-based offline downloading for both **image-based chapters** (manga/manhwa/comics) and **text-based chapters** (novels).

---

## SuwatteChapterDownloader

```kotlin
class SuwatteChapterDownloader(
    private val httpClient: OkHttpClient = SuwatteJsRuntime.defaultHttpClient
)
```

All flows execute on `Dispatchers.IO` via `.flowOn(Dispatchers.IO)`.

---

## Manga Downloads

```kotlin
fun downloadChapterPages(
    runtime: SuwatteJsRuntime,
    contentId: String,
    chapterId: String,
    outputDir: File
): Flow<SuwatteDownloadStatus>
```

Step-by-step execution:
1. Calls `runtime.getChapterPages(contentId, chapterId)`. If empty, emits `SuwatteDownloadStatus.Error(IOException("No pages returned..."))`.
2. Creates `outputDir` (`mkdirs()`).
3. Emits `Downloading(0, total, 0f)`.
4. For each `page` at `index`:
   - **Base64 pages (`!page.b64.isNullOrBlank()`)**: Decodes `Base64` bytes to `0001.bin`, `0002.bin`, etc.
   - **URL pages (`page.url`)**: Resolves final URL + headers via `runtime.resolveImageRequest(rawUrl, contextJson = page.contextJson)`, ensures `User-Agent` is set, and downloads via OkHttp.
5. Emits `Downloading(index + 1, total, (index + 1).toFloat() / total)`.
6. Emits `Completed(outputDir, total)`.

---

## Novel Downloads

```kotlin
fun downloadChapterText(
    runtime: SuwatteJsRuntime,
    contentId: String,
    chapterId: String,
    outputDir: File
): Flow<SuwatteDownloadStatus>
```

1. Emits `Downloading(0, 1, 0f)`.
2. Calls `runtime.getChapterText(contentId, chapterId)`.
3. Creates `outputDir` and writes `chapter.html` (if `format.equals("html", ignoreCase = true)`) or `chapter.txt` in UTF-8.
4. Emits `Downloading(1, 1, 1f)` followed by `Completed(outputDir, 1)`.

---

## Image Handling

### File Naming
Pages are zero-padded to 4 digits: `0001.jpg`, `0002.png`, `0003.webp`, etc.

### Extension Detection (`guessExtension`)
1. Inspects the HTTP `Content-Type` header (`png`, `webp`, `gif`, `avif`, `jpeg`/`jpg`).
2. Falls back to the URL path extension (stripping `?query` and `#fragment`) if it matches `jpg`, `jpeg`, `png`, `webp`, `gif`, or `avif`.
3. Defaults to `jpg`.

---

## Download Progress

```kotlin
downloader.downloadChapterPages(runtime, contentId, chapterId, outDir).collect { status ->
    when (status) {
        is SuwatteDownloadStatus.Downloading -> {
            val pct = (status.progress * 100).toInt()
            println("Page ${status.downloadedPages}/${status.totalPages} ($pct%)")
        }
        is SuwatteDownloadStatus.Completed -> {
            println("Done! Saved ${status.totalPages} items to ${status.outputDir.absolutePath}")
        }
        is SuwatteDownloadStatus.Error -> {
            println("Download failed: ${status.cause.message}")
        }
    }
}
```

---

## Download Status

```kotlin
sealed class SuwatteDownloadStatus {
    data class Downloading(
        val downloadedPages: Int,
        val totalPages: Int,
        val progress: Float
    ) : SuwatteDownloadStatus()

    data class Completed(
        val outputDir: File,
        val totalPages: Int
    ) : SuwatteDownloadStatus()

    data class Error(
        val cause: Throwable
    ) : SuwatteDownloadStatus()
}
```

---

## Error Handling

All exceptions inside the download flow (network failures, non-2xx HTTP codes, empty image bodies, missing URL/b64, or JS runtime exceptions) are caught and emitted as `SuwatteDownloadStatus.Error(cause)` rather than terminating the collector with an uncaught exception.
