# 02. Installation & Setup

## Requirements

| Requirement | Minimum / Target | Notes |
| :--- | :--- | :--- |
| **JDK** | Java 17 (`jvmToolchain(17)`) | Required for compilation and runtime (`java.util.Base64`, `javax.crypto`, etc.). |
| **Kotlin** | Kotlin 2.1+ (built with `2.4.21`) | Uses `kotlinx-coroutines-core:1.10.1` and `kotlinx-serialization-json:1.7.3`. |
| **Gradle** | Gradle 8.11.1+ (wrapper included) | Root module uses `kotlin("jvm")`. |
| **Android** | `minSdk 26`+ recommended | Requires `INTERNET` permission; `usesCleartextTraffic="true"` optional for HTTP-only sites. |

---

## Installation

### 1. Local Maven (`publishToMavenLocal`)

Clone the repository and publish `com.github.verizonkert:suwatte-kit:0.1.0` to `~/.m2/repository`:

```bash
git clone https://github.com/verizonkert/suwatte-kit.git
cd suwatte-kit
./gradlew publishToMavenLocal
```

### 2. JitPack (GitHub Tag)

The repository is tagged at `v0.1.0` (`https://github.com/verizonkert/suwatte-kit.git`), so you can also consume it via JitPack:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenLocal()
        mavenCentral()
        google()
        maven { url = uri("https://jitpack.io") }
    }
}
```

---

## Gradle Setup

Add the dependency to your app or module `build.gradle.kts`:

```kotlin
dependencies {
    // From publishToMavenLocal():
    implementation("com.github.verizonkert:suwatte-kit:0.1.0")

    // Or via JitPack:
    // implementation("com.github.verizonkert:suwatte-kit:v0.1.0")
}
```

### Dependency Footprint

`suwatte-kit` declares two `api` dependencies (visible on your compile classpath) and five `implementation` dependencies:

- **API**:
  - `org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.1`
  - `com.squareup.okhttp3:okhttp:4.12.0`
- **Implementation**:
  - `org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3`
  - `io.github.dokar3:quickjs-kt:1.1.0`
  - `org.jsoup:jsoup:1.18.1`
  - `org.json:json:20240303`
- **Compile-only**:
  - `org.jspecify:jspecify:1.0.0`

---

## Basic Configuration

### 1. Android Manifest

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application
        android:usesCleartextTraffic="true">
        ...
    </application>
</manifest>
```

### 2. Custom `OkHttpClient` (Optional)

By default, `SuwatteRepoParser`, `SuwatteJsRuntime`, `SuwatteKitManager`, and `SuwatteChapterDownloader` use a built-in `OkHttpClient` with 30s connect/read timeouts and redirect following enabled. You can pass your own configured `OkHttpClient` (e.g., with a custom `CookieJar`, DNS-over-HTTPS, or logging interceptor):

```kotlin
val customHttp = OkHttpClient.Builder()
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .followRedirects(true)
    .build()

val manager = SuwatteKitManager(
    extensionsDir = File(filesDir, "suwatte-extensions"),
    httpClient = customHttp,
    isSafeModeEnabled = false,
    webViewBridge = null
)
```

---

## First Integration

A complete minimal workflow — fetch a repository, install an extension, browse a home feed, search, inspect a title, and list chapters:

```kotlin
import com.suwattekit.SuwatteItemListRequest
import com.suwattekit.SuwatteKitManager
import com.suwattekit.SuwatteRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    val manager = SuwatteKitManager(File("extensions/suwatte"))

    try {
        // 1. Fetch repository catalog
        val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")
        println("Repository: ${catalog.listName} (${catalog.sources.size} sources)")

        // 2. Install & load a source
        val target = catalog.sources.first { it.id == "en.ldez.mangahub" }
        val installed = manager.installFromRemote(target)
        val runtime = manager.getOrLoadSource(installed)

        // 3. Browse home feeds
        val home = runtime.getHomePage()
        val firstFeed = home.feeds.first()
        val list = runtime.getItemList(firstFeed.list ?: SuwatteItemListRequest(key = firstFeed.id), page = 1)
        println("Feed '${firstFeed.title}' returned ${list.items.size} items")

        // 4. Inspect first item details and chapters
        val firstItem = list.items.first()
        val content = runtime.getContent(firstItem.id)
        val chapters = content.chapters.ifEmpty { runtime.getChapters(firstItem.id) }
        println("${content.title}: ${chapters.size} chapters")
    } finally {
        manager.closeAll()
    }
}
```
