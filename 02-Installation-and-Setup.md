# 02. Installation & Setup

## Requirements

- **JDK**: Java 17 or higher (`jvmToolchain(17)`)
- **Kotlin**: 2.1+ (built with Kotlin 2.4.21)
- **Android** (if targeting Android): `minSdk 26` or higher recommended, `INTERNET` permission in `AndroidManifest.xml`

---

## Installation

### Option 1: Publish to Maven Local

Clone `suwatte-kit` and publish to your local Maven repository:

```bash
git clone https://github.com/verizonkert/suwatte-kit.git
cd suwatte-kit
./gradlew publishToMavenLocal
```

### Option 2: JitPack / GitHub Maven

Add `mavenLocal()` (for local builds) or JitPack to `settings.gradle.kts` and depend on the artifact:

```kotlin
dependencyResolutionManagement {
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

In your app or module `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:suwatte-kit:0.1.0")
}
```

Transitive API dependencies exposed by `suwatte-kit`:
- `org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.1`
- `com.squareup.okhttp3:okhttp:4.12.0`

Internal dependencies bundled cleanly:
- `io.github.dokar3:quickjs-kt:1.1.0`
- `org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3`
- `org.jsoup:jsoup:1.18.1`
- `org.json:json:20240303`

---

## Basic Configuration

For Android applications, add Internet permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Optionally configure a shared `OkHttpClient` (for custom timeouts, interceptors, cookie jars, or proxies) and pass it to `SuwatteRepoParser`, `SuwatteKitManager`, `SuwatteJsRuntime`, and `SuwatteChapterDownloader`.

---

## First Integration

```kotlin
import com.suwattekit.SuwatteKitManager
import com.suwattekit.SuwatteRepoParser
import kotlinx.coroutines.runBlocking
import java.io.File

fun main() = runBlocking {
    val manager = SuwatteKitManager(File("extensions/suwatte"))

    // 1. Fetch a Suwatte repository catalog
    val catalog = SuwatteRepoParser.fetchCatalog("https://ld3z.github.io/suwatte-sources")

    // 2. Install the first source
    val installed = manager.installFromRemote(catalog.sources.first())

    // 3. Load and execute the source
    val runtime = manager.getOrLoadSource(installed)
    val home = runtime.getHomePage()
    println("Loaded ${home.feeds.size} feeds from ${installed.source.name}")

    manager.closeAll()
}
```
