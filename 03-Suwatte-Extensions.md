# 03. Suwatte Extensions

## Extension Overview

Suwatte extensions are compiled JavaScript bundles distributed with the `.stt` extension. Unlike Mihon APKs (native Android DEX bytecode), Suwatte extensions are platform-independent JavaScript programs designed to run inside an embedded JS engine (JavaScriptCore on iOS/macOS, or QuickJS in `suwatte-kit`).

---

## Extension Structure

A compiled `.stt` file is a self-contained IIFE/CommonJS bundle. Depending on which Suwatte SDK era built it, it contains:

1. **Optional Leading Directives**:
   - `"use httpclient";` — Standard HTTP-based extension.
   - `"use webkit";` — Extension that requires native WebView evaluation (`globalThis.WebView`).
2. **Bundled Dependencies**: Helper modules, constants, parsers, GraphQL queries, and polyfills (e.g., `process` / `Buffer` shims from `esbuild`).
3. **External `require()` Calls** (primarily in legacy Browserify bundles): `cheerio`, `moment`, `he`, `crypto-js`, `@suwatte/daisuke`.
4. **Exported Entry Point**: Either `SourcePackage` (v7) or `STTPackage` (v5/v6).

---

## Extension Package

`SuwatteJsRuntime` resolves the active delegate from `DELEGATE_BOOTSTRAP_JS` in this priority order:

```js
var __sk_delegate = (typeof SourcePackage !== 'undefined' && typeof SourcePackage.bootstrap === 'function')
    ? SourcePackage.bootstrap()
    : ((typeof STTPackage !== 'undefined' && STTPackage.Target)
        ? __sk_createLegacyAdapter(STTPackage.Target)
        : {});
```

---

## SourcePackage

Modern `@suwatte/toolchain` extensions assign a global `SourcePackage` object:

```js
"use httpclient";
var global = globalThis, SourcePackage = (() => {
  // ... bundled TypeScript modules ...
  return {
    SourceMetadata: {
      id: "en.ldez.mangahub",
      name: "MangaHub",
      version: 1.6,
      website: "https://mangahub.io",
      languages: ["en"],
      rating: 2,
      thumbnail: "mangahub.jxl"
    },
    SourceConfiguration: null,
    bootstrap: function() {
      return new MangaHub(); // instantiated with optional variant args
    }
  };
})();
```

When `SourcePackage.bootstrap()` is called, it returns an instance of the source's `Delegate` class.

---

## Delegate Interface

Modern v7 sources implement `@suwatte/toolchain`'s `Delegate` interface. `SuwatteJsRuntime` supports the following methods:

| Delegate Method | Required | Description |
| :--- | :--- | :--- |
| `getConfiguration()` | Optional | Returns `{ imageReferer, endpoint, useClientForImageRequests, urlHosts }`. |
| `getSetupState()` | Optional | Returns `{ ready: boolean, message?: string }`. |
| `getHomePage()` | Optional | Returns `{ feeds: HomePageFeed[] }`. |
| `getItemList(request, page)` | Optional | Returns `{ total?, isLastPage, items }`. |
| `getItemPage(key, page)` | Optional | Returns `{ sections, isLastPage }`. |
| `getPageSectionItems(sectionKey, pageKey)` | Optional | Returns `Item[]` for lazy sections. |
| `getSearchResults(request, page)` | Core | Returns `{ total?, isLastPage, items }`. |
| `getSortOptions()` | Optional | Returns `{ options: LabeledOption[], disableOrdering? }`. |
| `getSearchFilters()` | Optional | Returns `SearchFilter[]` (`PropWrapper` or normalized `{ type, props }`). |
| `getSearchScopes()` | Optional | Returns `{ defaultScopeId, scopes }`. |
| `getSearchOptions(scopeId)` | Optional | Returns `{ filters?, sortOptions? }` for a scope. |
| `getContent(contentId)` | Core | Returns full `Content` metadata and optional `chapters`. |
| `getChapters(contentId)` | Optional | Returns `Chapter[]`. |
| `getChapterPages(contentId, chapterId)` | Optional | Returns `ChapterPage[]` for image titles. |
| `getChapterText(contentId, chapterId)` | Optional | Returns `{ format, body }` for `ContentType.NOVEL` titles. |
| `willRequestImage(request)` | Optional | Mutates `{ url, headers, context }` before image download. |

---

## Extension Metadata

In a `sources.json` catalog, each extension declares:
- `id` & `variantId` (e.g. `en.ldez.ehentai`)
- `sourceId` (shared across language variants, e.g. `ehentai`)
- `name`, `version`, `website`, `languages`, `rating` (`0..3`)
- `thumbnail` & `path`
- `environment` (`"jsc"` or `"source"`)
- `capabilities` (e.g. `["novels"]`, `["signIn"]`, `["librarySync"]`)
- `config` (`imageReferer`, `endpoint`, `useClientForImageRequests`, `urlHosts`)

---

## Extension Lifecycle

1. **Fetch**: `SuwatteRepoParser.fetchCatalog(url)` downloads `sources.json` or `runners.json`.
2. **Install**: `SuwatteKitManager.installFromRemote(source)` writes `source.stt` + `metadata.json` to disk.
3. **Load**: `SuwatteKitManager.getOrLoadSource(installed)` creates a `SuwatteJsRuntime`.
4. **Bootstrap**: On the first `suspend` method call, QuickJS initializes polyfills and evaluates the `.stt` bundle.
5. **Execute**: All `Delegate` calls reuse the warm QuickJS VM.
6. **Dispose**: `runtime.close()` or `manager.uninstall(id)` / `manager.closeAll()` destroys the VM and thread.

---

## Suwatte Toolchain

`@suwatte/toolchain` (`v1.3.0+`) is the official TypeScript SDK for Suwatte v7 sources:
- `suwatte build` compiles each source and its language variants via `esbuild` into `dist/sources/*.stt` and emits `dist/sources.json`.
- `SuwatteKitTest` and `AllSourcesSmokeTest` are tested directly against real `@suwatte/toolchain` builds (such as `ld3z/suwatte-sources`).

---

## Compatibility

| Extension Format | Support Level | Notes |
| :--- | :--- | :--- |
| **`SourcePackage` (`"use httpclient"`)** | Full | Tested across 147 bundles in `ld3z/suwatte-sources` (147/147 bootstrap) and 140 unique sources in `bergelmir.mantton.com`. |
| **`SourcePackage` (`"use webkit"`)** | Supported with `SuwatteWebViewBridge` | Requires passing a `SuwatteWebViewBridge` implementation (e.g., `AndroidWebViewBridge`). |
| **`STTPackage.Target` (`runners.json`)** | Supported | Legacy v5/v6 adapter maps `getDirectory`, `getDirectoryConfig`, `getSectionsForPage`, `getContent`, `getChapters`, `getChapterData`, `willRequestImage`. |
| **Sign-in / Auth Sources** | Runtime supported | Sources requiring login return `setupState.ready = false` or throw auth errors until credentials/tokens are stored. |
| **Cloudflare / Anti-bot Sites** | Target-dependent | Sites returning HTTP 403/503 challenges require custom cookies/headers or a WebView bridge. |
