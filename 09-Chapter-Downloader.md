## Downloader Overview

`suwatte-kit` includes two classes for offline saving:
- **`SuwatteChapterDownloader`**: Downloads a single chapter (manga pages or novel text) as a Kotlin `Flow<SuwatteDownloadStatus>` with optional `resume = true`.
- **`SuwatteDownloadQueue`**: Manages multiple chapter downloads at once with a concurrency limit, `pause`, `resume`, `retry`, `cancel`, and a live `StateFlow<List<SuwatteDownloadTask>>`.

---

## 1. Downloading a Single Chapter (`SuwatteChapterDownloader`)

### Manga / Comic Pages
```kotlin
val downloader = SuwatteChapterDownloader()
val outDir = File(filesDir, "downloads/${item.id}/${chapter.id}")

downloader.downloadChapterPages(
    runtime = runtime,
    contentId = item.id,
    chapterId = chapter.id,
    outputDir = outDir,
    resume = true // skips pages that are already downloaded on disk
).collect { status ->
    when (status) {
        is SuwatteDownloadStatus.Downloading ->
            println("${status.downloadedPages}/${status.totalPages} (${(status.progress * 100).toInt()}%)")
        is SuwatteDownloadStatus.Completed ->
            println("Saved ${status.totalPages} pages to ${status.outputDir}")
        is SuwatteDownloadStatus.Error ->
            println("Failed: ${status.cause.message}")
    }
}
```

Files are saved zero-padded in order: `0001.jpg`, `0002.png`, `0003.webp`, etc. (or `0001.bin` for Base64-encoded pages). Image headers (`Referer` + `willRequestImage` + `User-Agent`) are applied automatically.

### Novel Chapters
```kotlin
downloader.downloadChapterText(runtime, item.id, chapter.id, outDir).collect { status ->
    // Saves chapter.html (or chapter.txt) in UTF-8
}
```

---

## 2. Multi-Chapter Queue (`SuwatteDownloadQueue`)

Use `SuwatteDownloadQueue` when downloading multiple chapters in the background (for example, from an Android ViewModel):

```kotlin
val queue = SuwatteDownloadQueue(
    downloader = SuwatteChapterDownloader(),
    maxConcurrentDownloads = 2
)

// Enqueue chapters
val task = queue.enqueue(
    runtime = runtime,
    contentId = item.id,
    chapterId = chapter.id,
    outputDir = File(filesDir, "downloads/${item.id}/${chapter.id}"),
    isNovel = (content.contentType == SuwatteContentType.NOVEL)
)

// Control individual tasks
queue.pause(task.id)   // Pauses download (keeps already-downloaded pages)
queue.resume(task.id)  // Resumes from where it left off (resume = true)
queue.retry(task.id)   // Retries a FAILED or CANCELLED task
queue.cancel(task.id)  // Cancels the task
queue.clearCompleted() // Clears COMPLETED and CANCELLED tasks from the list

// Observe live progress in UI
queue.tasks.collect { taskList ->
    taskList.forEach { t ->
        println("${t.chapterId}: ${t.state} (${(t.progress * 100).toInt()}%)")
    }
}

// Shut down when done
queue.close()
```

---

## Download States & Error Handling

- **`SuwatteDownloadStatus`** (single-chapter `Flow`): `Downloading`, `Completed`, `Error(cause)`. Errors are emitted on the flow instead of throwing uncaught exceptions.
- **`SuwatteDownloadTaskState`** (queue): `QUEUED`, `DOWNLOADING`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`. Failed tasks record `errorMessage` so they can be retried with `queue.retry(taskId)`.
