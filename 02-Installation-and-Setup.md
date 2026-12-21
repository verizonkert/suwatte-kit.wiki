## Requirements

- **Java**: JDK 17 or higher (`jvmToolchain(17)`)
- **Kotlin**: 2.1+ (built with Kotlin `2.4.21`)
- **Android** *(optional)*: `minSdk 26`+ recommended, with `INTERNET` permission

---

## Installation

### Step 1: Publish to Local Maven

Clone the repository and publish `com.github.verizonkert:suwatte-kit:0.1.0` to your local `~/.m2/repository`:

```bash
git clone https://github.com/verizonkert/suwatte-kit.git
cd suwatte-kit
./gradlew publishToMavenLocal
```

### Step 2: Enable `mavenLocal()` in Your Project

In your root `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        mavenLocal()
        mavenCentral()
        google()
    }
}
```

---

## Gradle Setup

Add `suwatte-kit` to your app or module `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:suwatte-kit:0.1.0")
}
```

> **What's included automatically:** `kotlinx-coroutines-core`, `okhttp`, `quickjs-kt`, `kotlinx-serialization-json`, `jsoup`, and `org.json`. You do not need to add them manually unless you want a newer version.

---

## Basic Configuration (Android)

Add `INTERNET` permission to your `AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />

    <!-- Optional: only needed if an extension targets plain http:// URLs -->
    <application android:usesCleartextTraffic="true">
        ...
    </application>
</manifest>
```

---

## First Integration (5-Minute Quickstart)

This complete example fetches a repository, installs a source, loads its home feed, and prints the first title's chapter count:

```kotlin
import com.suwattekit.SuwatteItemListRequest
import com.suwattekit.SuwatteKitManager
import com.suwattekit.SuwatteRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    // 1. Create a manager pointing to a writable folder
    val manager = SuwatteKitManager(File("extensions/suwatte"))

    try {
        // 2. Fetch a Suwatte repository catalog
        val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")
        println("Loaded '${catalog.listName}' with ${catalog.sources.size} sources")

        // 3. Install & load the first supported source
        val source = catalog.supportedSources(allowWebView = false).first()
        val installed = manager.installFromRemote(source)
        val runtime = manager.getOrLoadSource(installed)

        // 4. Browse the first home feed
        val home = runtime.getHomePage()
        val feed = home.feeds.first()
        val items = runtime.getItemList(feed.list ?: SuwatteItemListRequest(key = feed.id), page = 1)
        println("Feed '${feed.title}' returned ${items.items.size} titles")

        // 5. Fetch full details & chapters for the first title
        val firstTitle = items.items.first()
        val details = runtime.getContent(firstTitle.id)
        val chapters = details.chapters.ifEmpty { runtime.getChapters(firstTitle.id) }
        println("${details.title}: ${chapters.size} chapters")
    } finally {
        // 6. Shut down QuickJS threads cleanly when done
        manager.closeAll()
    }
}
```
