## Downloader Overview

`SuwatteChapterDownloader` provides reactive, coroutine-Flow-based offline downloading for both **image-based chapters** (manga/manhwa/comics) and **text-based chapters** (novels), with built-in page-level resume support.

For multi-chapter orchestration, `SuwatteDownloadQueue` builds on `SuwatteChapterDownloader` to provide bounded concurrency, `pause`, `resume`, `retry`, `cancel`, and a reactive `StateFlow<List<SuwatteDownloadTask>>`.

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
    outputDir: File,
    resume: Boolean = false
): Flow<SuwatteDownloadStatus>
```

Step-by-step execution:
1. Calls `runtime.getChapterPages(contentId, chapterId)`. If empty, emits `SuwatteDownloadStatus.Error(IOException("No pages returned..."))`.
2. Creates `outputDir` (`mkdirs()`).
3. Emits `Downloading(0, total, 0f)`.
4. For each `page` at `index`:
   - **Resume check**: When `resume = true`, if a non-empty file for `index` already exists (`0001.jpg`, `0001.png`, etc.), it skips re-downloading and advances progress.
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

## Multi-Chapter Queue (`SuwatteDownloadQueue`)

```kotlin
class SuwatteDownloadQueue(
    private val downloader: SuwatteChapterDownloader = SuwatteChapterDownloader(),
    maxConcurrentDownloads: Int = 2,
    private val scope: CoroutineScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
) : Closeable
```

### Queue Operations
- `enqueue(runtime, contentId, chapterId, outputDir, isNovel = false, id = UUID): SuwatteDownloadTask`
- `pause(taskId: String)` — Cancels active job with `PauseSignal` and marks state `PAUSED`.
- `resume(taskId: String)` — Re-queues paused task with `resume = true` (skipping already-downloaded pages).
- `retry(taskId: String)` — Re-queues a `FAILED` or `CANCELLED` task with `resume = true`.
- `cancel(taskId: String)` — Cancels active job and marks state `CANCELLED`.
- `clearCompleted()` — Removes `COMPLETED` and `CANCELLED` tasks.
- `tasks: StateFlow<List<SuwatteDownloadTask>>` — Observe live queue state in Compose/UI.
- `close()` — Cancels all jobs and closes the queue scope.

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
downloader.downloadChapterPages(runtime, contentId, chapterId, outDir, resume = true).collect { status ->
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

All exceptions inside the download flow (network failures, non-2xx HTTP codes, empty image bodies, missing URL/b64, or JS runtime exceptions) are caught and emitted as `SuwatteDownloadStatus.Error(cause)` rather than terminating the flow collector. In `SuwatteDownloadQueue`, errors transition the task to `SuwatteDownloadTaskState.FAILED` with `errorMessage` populated so it can be retried later via `retry(taskId)`.
