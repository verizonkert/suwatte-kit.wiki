## Extension Overview

A **Suwatte extension** is a single JavaScript file with a `.stt` extension (for example, `mangahub.stt`).

Unlike Mihon extensions (which are compiled Android APKs), Suwatte extensions are **cross-platform JavaScript bundles**. Each `.stt` file contains everything needed to talk to a specific website or API — scraping rules, search filters, chapter parsers, and metadata — and runs inside `suwatte-kit`'s embedded **QuickJS** JavaScript engine.

---

## Two Generations of Suwatte Extensions

Suwatte extensions come in two formats depending on when they were built. **`suwatte-kit` supports both automatically:**

| Feature | Modern (Suwatte v7) | Legacy (Suwatte v5 / v6) |
| :--- | :--- | :--- |
| **SDK / Builder** | `@suwatte/toolchain` + `esbuild` | `@suwatte/daisuke` + `browserify` |
| **Repository Manifest** | `sources.json` | `runners.json` |
| **Script Folder** | `sources/<path>.stt` | `runners/<path>.stt` |
| **JS Global Export** | `SourcePackage` | `STTPackage` |
| **Example Repos** | `ld3z/suwatte-sources`, `bergelmir.mantton.com`, `plehxh.github.io/mdot-suwa/` | `aegir.mantton.com` |

---

## Inside a `.stt` File

Every `.stt` bundle is a self-contained JavaScript program with up to three parts:

1. **Optional Mode Directive (top of the file)**:
   - `"use httpclient";` — Normal extension that uses HTTP requests (`HttpClient` / `OkHttp`). Runs everywhere (Android & JVM).
   - `"use webkit";` — Browser-assisted extension that needs a real WebView (`globalThis.WebView`) to evaluate page JavaScript or pass site checks. Requires a `SuwatteWebViewBridge`.
2. **Source Logic & Helpers**:
   - Compiled TypeScript classes, HTML/JSON parsers, and any bundled helpers.
   - Legacy bundles may also call `require("cheerio")`, `require("moment")`, `require("he")`, or `require("crypto-js")` — all of which `suwatte-kit` provides natively.
3. **Package Entry Point**:
   - **Modern (`SourcePackage`)**: Exposes `SourceMetadata`, `SourceConfiguration`, and `bootstrap()`, which creates the source instance.
   - **Legacy (`STTPackage`)**: Exposes `STTPackage.Target`, which `suwatte-kit` wraps in an automatic adapter so it works with the exact same Kotlin API.

```js
// Example of what a modern .stt bundle looks like at the top and bottom:
"use httpclient";
var global = globalThis, SourcePackage = (() => {
  // ... compiled extension code ...
  return {
    SourceMetadata: { id: "en.ldez.mangahub", name: "MangaHub", version: 1.6 },
    SourceConfiguration: null,
    bootstrap: function() { return new MangaHub(); }
  };
})();
```

---

## How `suwatte-kit` Loads an Extension

When you load an extension through `SuwatteKitManager`, `suwatte-kit` handles everything in 4 simple steps:

```
1. Fetch Catalog        SuwatteRepoParser.fetchCatalog(repoUrl)
                        -> Reads sources.json (or falls back to runners.json)
                                   |
                                   v
2. Validate & Install   SuwatteKitManager.installFromRemote(source)
                        -> Validates script, saves source.stt + metadata.json + source.sha256
                                   |
                                   v
3. Load Runtime         SuwatteKitManager.getOrLoadSource(installed)
                        -> Creates a cached SuwatteJsRuntime for that sourceId
                                   |
                                   v
4. Lazy Bootstrap       First suspend call (e.g. runtime.getHomePage())
                        -> Starts QuickJS, injects bridges, runs SourcePackage.bootstrap()
```

You never have to inspect whether a `.stt` file is `SourcePackage` or `STTPackage` — `SuwatteJsRuntime` detects it automatically and exposes the same Kotlin `suspend` methods for both.

---

## What an Extension Can Do (`Delegate` Methods)

In Suwatte v7, an extension implements the `Delegate` interface. Here is how each JS method maps to `SuwatteJsRuntime` in Kotlin:

### Discovery & Browsing
| Kotlin Method (`SuwatteJsRuntime`) | JS `Delegate` Method | What It Does |
| :--- | :--- | :--- |
| `getConfiguration()` | `getConfiguration()` | Gets `imageReferer`, `urlHosts`, and endpoints. |
| `getSetupState()` | `getSetupState()` | Checks if the source is ready (e.g. returns `ready = false` if login is needed). |
| `getHomePage()` | `getHomePage()` | Gets the home screen feeds (e.g. "Popular", "Latest Updates"). |
| `getItemList(request, page)` | `getItemList(req, page)` | Loads a page of titles for a specific home feed. |
| `getItemPage(key, page)` | `getItemPage(key, page)` | Loads multi-section custom pages (if used by a feed). |
| `getPageSectionItems(sectionKey, pageKey)` | `getPageSectionItems(...)` | Loads items for a lazy section inside a custom page. |

### Search & Filters
| Kotlin Method (`SuwatteJsRuntime`) | JS `Delegate` Method | What It Does |
| :--- | :--- | :--- |
| `getSortOptions()` | `getSortOptions()` | Lists available sort orders (e.g. Popular, Latest, A–Z). |
| `getSearchFilters()` | `getSearchFilters()` | Lists filters (`TOGGLE`, `PICKER`, `SELECT` with include/exclude, `TEXT`). |
| `getSearchScopes()` | `getSearchScopes()` | Lists search categories/scopes if the source supports them. |
| `getSearchOptions(scopeId)` | `getSearchOptions(scopeId)` | Gets filters and sorts for a specific scope. |
| `getSearchResults(request, page)` | `getSearchResults(req, page)` | Searches titles using query text, sort order, and filter values. |

### Content, Chapters & Reading
| Kotlin Method (`SuwatteJsRuntime`) | JS `Delegate` Method | What It Does |
| :--- | :--- | :--- |
| `getContent(contentId)` | `getContent(id)` | Gets title details (cover, summary, status, genres, and sometimes chapters). |
| `getChapters(contentId)` | `getChapters(id)` | Gets the chapter list for a title. |
| `getChapterPages(contentId, chapterId)` | `getChapterPages(cid, chid)` | Gets image URLs (or Base64 pages) for **manga/comic** chapters. |
| `getChapterText(contentId, chapterId)` | `getChapterText(cid, chid)` | Gets HTML or plain text for **novel** chapters. |
| `resolveImageRequest(...)` | `willRequestImage(req)` | Adds required headers (like `Referer`) or rewrites image URLs before download. |

---

## Extension Metadata & Language Variants

A single website often provides multiple language entries in `sources.json`:
- **`sourceId`**: Shared parent identifier (e.g., `"ehentai"`).
- **`id` / `variantId`**: Unique per-language identifier (e.g., `"en.ldez.ehentai"`, `"ja.ldez.ehentai"`).
- **`capabilities`**: Optional feature tags such as `"novels"` (uses `getChapterText`) or `"signIn"` (requires account login).
- **`environment`**: `"jsc"` / `"source"` (standard JS) or `"webkit"` / `"webview"` (needs `SuwatteWebViewBridge`).

You can check whether a catalog entry is runnable before installing it:

```kotlin
val runnableSources = catalog.supportedSources(allowWebView = myWebViewBridge != null)
```

---

## Compatibility Summary

| Extension Type | Works in `suwatte-kit`? | Notes |
| :--- | :--- | :--- |
| **Standard `"use httpclient"` (`SourcePackage`)** | Yes | Full support on both Android and JVM. |
| **Legacy `STTPackage.Target` (`runners.json`)** | Yes | Automatically adapted, including `cheerio`, `moment`, `he`, and `crypto-js` shims. |
| **Novel Extensions (`capabilities: ["novels"]`)** | Yes | Use `getChapterText()` / `downloadChapterText()`. |
| **`"use webkit"` Extensions** | Yes, with `SuwatteWebViewBridge` | Throws `"WebView runtime is not available"` if no `SuwatteWebViewBridge` is provided. |
| **Login-Required Extensions** | Depends on credentials | `getSetupState()` returns `ready = false` or calls fail until auth tokens are stored. |
| **Cloudflare / Anti-Bot Blocked Sites** | Site-dependent | Target websites returning HTTP 403/503 challenges require valid cookies or a WebView bridge. |
