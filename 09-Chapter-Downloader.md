# 09. Chapter Downloader

## Downloader Overview

`SuwatteChapterDownloader` downloads chapter pages (images) or novel text into a target directory on disk while emitting reactive progress updates via Kotlin `Flow<SuwatteDownloadStatus>`.

---

## SuwatteChapterDownloader

```kotlin
class SuwatteChapterDownloader(
    private val httpClient: OkHttpClient = SuwatteJsRuntime.defaultHttpClient
)
```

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

1. Calls `runtime.getChapterPages(contentId, chapterId)`.
2. Creates `outputDir` if it does not exist.
3. For each page:
   - If `page.b64` is present, decodes Base64 directly to `0001.bin`, `0002.bin`, etc.
   - Otherwise resolves the URL and headers via `runtime.resolveImageRequest(rawUrl, contextJson = page.contextJson)` and downloads the image with OkHttp.
4. Saves files zero-padded (`0001.jpg`, `0002.png`, `0003.webp`, etc.).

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

Calls `runtime.getChapterText(contentId, chapterId)` and writes UTF-8 output to `outputDir/chapter.html` (when `format == "html"`) or `outputDir/chapter.txt`.

---

## Image Handling

- **Header Injection**: Automatically applies headers returned by `willRequestImage` and `getConfiguration().imageReferer`, plus `SuwatteJsRuntime.DEFAULT_USER_AGENT` if no `User-Agent` is set.
- **Extension Detection**: Infers file extension (`png`, `webp`, `gif`, `avif`, `jpg`) from the HTTP `Content-Type` header first, falling back to the URL path extension or `jpg`.

---

## Download Progress

Both download methods run on `Dispatchers.IO` and emit:
1. Initial `Downloading(0, total, 0f)`
2. `Downloading(done, total, done.toFloat() / total)` after each page
3. Final `Completed(outputDir, total)`

---

## Download Status

```kotlin
sealed class SuwatteDownloadStatus {
    data class Downloading(val downloadedPages: Int, val totalPages: Int, val progress: Float) : SuwatteDownloadStatus()
    data class Completed(val outputDir: File, val totalPages: Int) : SuwatteDownloadStatus()
    data class Error(val cause: Throwable) : SuwatteDownloadStatus()
}
```

---

## Error Handling

Any exception (empty page list, missing URL/Base64, non-2xx HTTP status, or JS error) is caught and emitted as `SuwatteDownloadStatus.Error(cause)` rather than crashing the flow collector.
