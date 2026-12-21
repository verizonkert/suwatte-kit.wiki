Welcome to the **suwatte-kit** Wiki!

**suwatte-kit** is a lightweight **Kotlin/JVM and Android** library for discovering, validating, installing, and executing **Suwatte (`.stt`) JavaScript extensions** using **QuickJS** and **OkHttp**.

---

## Quick Navigation

| Section | Topic |
| :--- | :--- |
| [01. Overview](01-Overview) | What `suwatte-kit` is, core features, architecture flow, and project structure |
| [02. Installation & Setup](02-Installation-and-Setup) | Requirements, `publishToMavenLocal`, Gradle setup, and 5-minute quickstart |
| [03. Suwatte Extension System](03-Suwatte-Extension-System) | `.stt` structure (`SourcePackage` vs. `STTPackage`), `Delegate` methods, and compatibility |
| [04. JavaScript Runtime](04-JavaScript-Runtime) | QuickJS runtime, `SuwatteJsRuntime`, thread safety, `callTimeoutMs`, and VM auto-recovery |
| [05. Native API Bridges](05-Native-API-Bridges) | `HttpClient`, `NetworkClient`, `ObjectStore`, AES-256-GCM `SecureStore`, `Crypto`, `cheerio`, `WebView` |
| [06. Extension Management](06-Extension-Management) | `SuwatteKitManager`, `SuwatteExtensionValidator`, updates, integrity, caching, and uninstall |
| [07. Repository System](07-Repository-System) | Catalog formats (`sources.json`, `runners.json`), `SuwatteRepoParser`, and `supportedSources` |
| [08. Source API](08-Source-API) | Home feeds, search & filters, content details, chapters, pages, novel text, and image headers |
| [09. Chapter Downloader](09-Chapter-Downloader) | `SuwatteChapterDownloader` (`resume`), `SuwatteDownloadQueue` (`pause`/`resume`/`retry`/`cancel`) |
| [10. Data Models & Types](10-Data-Models-and-Types) | Catalog, source, home, search, filter, content, chapter, page, and download status models |
| [11. Development & Testing](11-Development-and-Testing) | Building from source, `SuwatteKitTest`, `SuwatteResponsibilitiesTest`, and debugging |
| [12. Security & Limitations](12-Security-and-Limitations) | QuickJS sandboxing, AES-256-GCM storage, SHA-256 validation, timeouts, and known limits |
| [13. References](13-References) | End-to-end examples, Android/JVM guides, repositories, troubleshooting, and FAQ |
