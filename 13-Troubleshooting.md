## Installation Issues

| Symptom | Cause | Solution |
| :--- | :--- | :--- |
| `Could not find com.github.verizonkert:suwatte-kit:0.1.0` | Artifact not published locally or `mavenLocal()` missing | Run `./gradlew publishToMavenLocal` in `suwatte-kit` and add `mavenLocal()` to `settings.gradle.kts`. |
| Gradle / Kotlin toolchain error | JDK < 17 | Configure JDK 17+ (`JAVA_HOME` or IDE Gradle JDK). |

---

## Runtime Errors

| Error Message | Cause | Solution |
| :--- | :--- | :--- |
| `WebView runtime is not available. Update Suwatte to a build that supports source WebView evaluation.` | Source uses `"use webkit"` / `globalThis.WebView` (e.g. `comix`, `templescan`) without a `SuwatteWebViewBridge`. | Provide a `SuwatteWebViewBridge` implementation (such as `AndroidWebViewBridge` on Android) to `SuwatteKitManager` / `SuwatteJsRuntime`. |
| `SuwatteRuntimeException` after `callTimeoutMs` | JS extension hung in an infinite loop or stalled promise. | `SuwatteJsRuntime` automatically resets the QuickJS VM (`resetVmAfterFailure()`). Increase `callTimeoutMs` if the target API is legitimately slow. |
| `Error: Cannot find module '<pkg>'` | Legacy `.stt` calls `require('<pkg>')` for an unshimmed module. | `cheerio`, `moment`, `he`, `crypto-js`, and `@suwatte/daisuke` are built in; add a shim in `RUNTIME_POLYFILLS_JS` if a new module is needed. |
| `not a function` inside extension's parser | Upstream API returned an unexpected shape (e.g. non-array field passed to `.map()`). | Inspect the JS stack trace line in the `.stt` bundle; usually an upstream site/API change or missing login state. |

---

## Extension Loading Errors

- **`SuwatteValidationException` during install**: Script was blank, exceeded 16 MB, failed `expectedSha256`, or failed `verifyRuntimeBootstrap = true`. Inspect `exception.errors`.
- **`verifyIntegrity(installed)` returns `false`**: The `.stt` file on disk is missing, empty, or does not match `source.sha256`. Re-install with `installFromRemote`.
- **`getOrLoadSource(sourceId)` returns `null`**: Confirm `metadata.json` and `source.stt` both exist in `<extensionsDir>/<sanitizedSourceId>/`.

---

## Repository Errors

- **404 on `sources.json`**: `SuwatteRepoParser.fetchCatalog(baseUrl)` automatically falls back to `runners.json`. If passing a direct `.json` URL, verify whether the host serves `sources.json` or `runners.json`.
- **Unsupported environment entries**: Use `catalog.supportedSources(allowWebView)` to filter out unsupported environments before displaying or installing.

---

## Network Errors

- **HTTP 403 / 503 / Cloudflare challenge**: Target site is blocking non-browser requests. Provide a custom `OkHttpClient` with valid cookies/headers or use `SuwatteWebViewBridge`.
- **`You are currently logged out.` / `authRequired`**: Source requires authentication (e.g. `madokami`). Populate session credentials/tokens in `ObjectStore` / `SecureStore`.
- **PKIX / Certificate errors (`CertPathValidatorException`)**: Target site's SSL certificate is expired or misconfigured on the remote server.

---

## Download Errors

- **HTTP 403 downloading page images**: Ensure you call `runtime.resolveImageRequest(page.url, contextJson = page.contextJson)` (or use `SuwatteChapterDownloader`), which applies `willRequestImage` and `getConfiguration().imageReferer` (`Referer` header) plus `User-Agent`.
- **Interrupted multi-page download**: Re-run `downloadChapterPages(..., resume = true)` or call `queue.retry(taskId)` / `queue.resume(taskId)` to skip already-downloaded pages.
- **`No pages returned for chapter`**: Check whether the title is a novel (`content.contentType == SuwatteContentType.NOVEL`); novel sources implement `getChapterText` instead of `getChapterPages`.

---

## FAQ

**Q: Is `suwatte-kit` Android-only?**
No. The core library is pure Kotlin/JVM (`kotlin("jvm")`) and runs on Android, desktop JVM, and server JVM.

**Q: Are `ObjectStore` and `SecureStore` persisted across restarts?**
Yes. By default `SuwatteKitManager(..., persistStores = true)` uses `DiskSuwatteStoreProvider`, persisting `object_store.json` and AES-256-GCM encrypted `secure_store.enc`.

**Q: Which Suwatte repositories work out of the box?**
Any `sources.json` (v7) or `runners.json` (v5/v6) repository — including `ld3z/suwatte-sources`, `bergelmir.mantton.com`, `aegir.mantton.com`, and `plehxh.github.io/mdot-suwa/`.
