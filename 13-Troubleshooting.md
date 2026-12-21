# 13. Troubleshooting

## Installation Issues

- **Artifact not found (`com.github.verizonkert:suwatte-kit:0.1.0`)**:
  Ensure `./gradlew publishToMavenLocal` was run and `mavenLocal()` is listed in `dependencyResolutionManagement.repositories` in `settings.gradle.kts`.
- **Java version mismatch**:
  `suwatte-kit` targets Java 17 (`jvmToolchain(17)`). Ensure your project uses JDK 17+.

---

## Runtime Errors

- **`"WebView runtime is not available"`**:
  The extension uses `"use webkit"` / `globalThis.WebView` (e.g. `comix`, `templescan`). Pass a `SuwatteWebViewBridge` implementation to `SuwatteKitManager` or `SuwatteJsRuntime`.
- **`Error: Cannot find module '<name>'"`**:
  The `.stt` bundle calls `require("<name>")` for an unbundled dependency. `suwatte-kit` currently shims `cheerio`, `moment`, `he`, `crypto-js`, and `@suwatte/daisuke`.
- **Extension-specific data errors (e.g. `not a function` on `.map`)**:
  Usually caused by an upstream API returning an unexpected payload shape (or missing login) inside the extension's own parser.

---

## Extension Loading Errors

- **`Invalid URL` / empty `scriptUrl`**:
  Check that `SuwatteCatalogSource.scriptUrl` is set when constructing a `SuwatteCatalogSource` manually, or use `SuwatteRepoParser.fetchCatalog(...)`.
- **`getOrLoadSource(sourceId)` returns `null`**:
  Verify the extension was installed into `extensionsDir` and both `metadata.json` and `source.stt` exist inside `<extensionsDir>/<sanitizedSourceId>/`.

---

## Repository Errors

- **404 fetching `sources.json`**:
  `SuwatteRepoParser.fetchCatalog(baseUrl)` automatically falls back to `runners.json`. If you pass a direct `.json` URL, ensure the filename (`sources.json` or `runners.json`) matches what the host serves.

---

## Network Errors

- **HTTP 403 / Cloudflare challenges**:
  Some target sites block non-browser HTTP clients with Cloudflare or anti-bot rules. You can supply a custom `OkHttpClient` with cookies/headers or use a `SuwatteWebViewBridge` for WebView-enabled sources.
- **`You are currently logged out.` / `authRequired`**:
  Sources with `"signIn"` capability require account credentials or session tokens in `ObjectStore` / `SecureStore`.

---

## Download Errors

- **403 when loading chapter images**:
  Always resolve page URLs with `runtime.resolveImageRequest(page.url, contextJson = page.contextJson)` or use `SuwatteChapterDownloader`, which automatically applies `willRequestImage` and `getConfiguration().imageReferer`.

---

## FAQ

**Q: Does `suwatte-kit` work on pure JVM without Android?**
Yes. The core `suwatte-kit` module is a pure Kotlin/JVM library (`kotlin("jvm")`).

**Q: Does it support both manga/comics and novels?**
Yes. Use `getChapterPages` / `downloadChapterPages` for image-based titles and `getChapterText` / `downloadChapterText` for `SuwatteContentType.NOVEL` titles.

**Q: Does it support both `sources.json` and `runners.json` repos?**
Yes. Both v7 (`SourcePackage`) and legacy v5/v6 (`STTPackage.Target`) formats are supported.
