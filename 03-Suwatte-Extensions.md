# 03. Suwatte Extensions

## Extension Overview

Suwatte extensions are self-contained JavaScript bundles distributed with the `.stt` file extension. Each `.stt` file encapsulates a source's scraping/API logic, metadata, and configuration.

---

## Extension Structure

A Suwatte extension repository typically contains:
- **`sources.json`** (v7) or **`runners.json`** (v5/v6) — Catalog manifest listing all available sources/variants.
- **`sources/<path>.stt`** (or **`runners/<path>.stt`**) — Compiled JavaScript bundle for each source.
- **`assets/<thumbnail>`** — Optional source icon/thumbnail image.

---

## Extension Package

When evaluated in QuickJS, `.stt` bundles expose one of two global package objects:

1. **`SourcePackage`** (Modern `@suwatte/toolchain` / v7 bundles, bundled with `esbuild`).
2. **`STTPackage`** (Legacy `@suwatte/daisuke` / v5–v6 bundles, bundled with `browserify`).

Both formats are automatically detected and supported by `SuwatteJsRuntime`.

---

## SourcePackage

Modern `.stt` bundles begin with an optional runtime directive (`"use httpclient";` or `"use webkit";`) and assign a global `SourcePackage` object:

```js
"use httpclient";
var global = globalThis, SourcePackage = (() => {
  // ...
  return {
    SourceMetadata: { id: "en.ldez.mangahub", name: "MangaHub", version: 1.6, ... },
    SourceConfiguration: { ... },
    bootstrap: function() { return new MangaHub(); }
  };
})();
```

`SuwatteJsRuntime` strips leading `"use ..."` directives before evaluation and invokes `SourcePackage.bootstrap()` to obtain the active `Delegate` instance.

---

## Delegate Interface

In `@suwatte/toolchain`, a source class implements `Delegate`. `SuwatteJsRuntime` supports:

| Method | Purpose |
| :--- | :--- |
| `getConfiguration()` | Image referer, URL hosts, endpoints |
| `getSetupState()` | Whether the source is ready (e.g. login/config check) |
| `getHomePage()` | Home feeds (`HomePageFeed` list) |
| `getItemList(request, page)` | Paged items for a feed/list |
| `getItemPage(key, page)` | Multi-section item pages |
| `getPageSectionItems(sectionKey, pageKey)` | Lazy-loaded page section items |
| `getSearchResults(request, page)` | Keyword + filter + sort search |
| `getSearchFilters()` | Dynamic search filters (`toggle`, `picker`, `select`, `text`) |
| `getSortOptions()` | Available sort keys and ordering behavior |
| `getSearchScopes()` / `getSearchOptions(scopeId)` | Scoped search definitions |
| `getContent(contentId)` | Full title details, tags, credits, and optional chapters |
| `getChapters(contentId)` | Chapter list for a title |
| `getChapterPages(contentId, chapterId)` | Image pages for manga/comic chapters |
| `getChapterText(contentId, chapterId)` | HTML/plain-text body for novel chapters |
| `willRequestImage(request)` | Per-image URL/header rewriting before download |

---

## Extension Metadata

Source metadata is declared in `sources.json` / `runners.json` and mirrored on `SourcePackage.SourceMetadata` (`id`, `name`, `version`, `website`, `languages`, `rating`, `thumbnail`, `capabilities`, `config`). See [07. Repository System](07-Repository-System) and [10. Models & Data Structures](10-Models-and-Data-Structures) for all fields.

---

## Extension Lifecycle

1. **Discovery**: `SuwatteRepoParser.fetchCatalog(repoUrl)` parses `sources.json` or `runners.json`.
2. **Installation**: `SuwatteKitManager.installFromRemote(source)` downloads the `.stt` file to disk alongside `metadata.json`.
3. **Instantiation**: `SuwatteKitManager.getOrLoadSource(installed)` creates a `SuwatteJsRuntime`.
4. **Lazy Bootstrap**: On the first suspend call, QuickJS initializes polyfills, evaluates the `.stt` script, and calls `SourcePackage.bootstrap()` (or wraps `STTPackage.Target`).
5. **Execution**: Subsequent calls reuse the same VM instance until `runtime.close()` or `manager.uninstall(...)`.

---

## Suwatte Toolchain

Modern repositories (such as `ld3z/suwatte-sources`) are authored in TypeScript using `@suwatte/toolchain` and built with `suwatte build`, which compiles each source and its variants into `.stt` bundles and generates `sources.json`.

---

## Compatibility

- **v7 / `@suwatte/toolchain` (`SourcePackage`)**: Full support for `"use httpclient"` sources, and `"use webkit"` sources when a `SuwatteWebViewBridge` is supplied.
- **v5/v6 / `@suwatte/daisuke` (`STTPackage.Target`)**: Supported via `__sk_createLegacyAdapter` (`getDirectory`, `getDirectoryConfig`, `getSectionsForPage`, `getContent`, `getChapters`, `getChapterData`, `willRequestImage`) with `cheerio`, `moment`, `he`, and `crypto-js` shims.
- **Unsupported without WebView**: Sources that require `"use webkit"` / `globalThis.WebView` will throw `"WebView runtime is not available"` unless a `SuwatteWebViewBridge` implementation is provided.
