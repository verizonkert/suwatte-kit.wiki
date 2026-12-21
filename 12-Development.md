# 12. Development

## Development Setup

1. Install **JDK 17** (`jvmToolchain(17)`).
2. Clone the repository:
   ```bash
   git clone https://github.com/verizonkert/suwatte-kit.git
   cd suwatte-kit
   ```
3. Use the included Gradle wrapper (`./gradlew` on macOS/Linux, `.\gradlew.bat` on Windows).

---

## Building from Source

```bash
# Compile, run default tests, and assemble JAR + sourcesJar + javadocJar
./gradlew build

# Publish com.github.verizonkert:suwatte-kit:0.1.0 to ~/.m2/repository
./gradlew publishToMavenLocal
```

---

## Project Architecture

Key design principles in `suwatte-kit`:
- **Pure JVM Core**: `build.gradle.kts` applies `kotlin("jvm")` with zero Android framework dependencies, allowing reuse in Android, desktop Compose, and CLI/server tools.
- **Thread-Affine QuickJS Safety**: Every `SuwatteJsRuntime` owns a single-thread daemon executor + `Mutex`, avoiding native QuickJS crashes under coroutine concurrency.
- **Decoupled WebView**: `SuwatteWebViewBridge` is an optional interface so Android hosts can plug in `android.webkit.WebView` without polluting the JVM core.
- **Dual-Generation Compatibility**: Supports both `@suwatte/toolchain` (`SourcePackage` / `sources.json`) and legacy `@suwatte/daisuke` (`STTPackage.Target` / `runners.json`).

---

## Testing

### Unit & Integration Tests (`SuwatteKitTest`)
```bash
./gradlew :test --tests "com.suwattekit.SuwatteKitTest"
```
Covers:
- `sources.json` & `runners.json` catalog parsing
- Full mock `SourcePackage` execution (`getConfiguration`, `getSetupState`, `getHomePage`, `getItemList`, `getSearchFilters`, `getSearchResults`, `getContent`, `getChapters`, `getChapterPages`, `getChapterText`, `ObjectStore`, `Crypto`, `URL`)
- `SuwatteWebViewBridge` integration (`load`, `evaluate`, `request`, `invalidate`)
- Real live `STTPackage.Target` verification against `https://aegir.mantton.com/`

### Multi-Repository Smoke Tests (`AllSourcesSmokeTest`)
```bash
./gradlew :test --tests "com.suwattekit.AllSourcesSmokeTest"
```
Tests bootstrapping, filter/sort inspection, and live delegate execution across 140+ extensions.

---

## Debugging

- **JS Stack Traces**: Uncaught JS exceptions include both `e.message` and `e.stack` inside the `RuntimeException` thrown in Kotlin.
- **Console Hook**: `console.log/info/warn/error/debug` in JS route to `__sk_log` in `SuwatteJsRuntime.kt`.
- **Network Inspection**: Pass a custom `OkHttpClient` with an OkHttp `EventListener` or `HttpLoggingInterceptor` to `SuwatteKitManager` / `SuwatteJsRuntime`.

---

## Contributing

1. Fork `https://github.com/verizonkert/suwatte-kit`.
2. Create a feature branch (`git checkout -b feat/my-change`).
3. Add or update unit tests in `src/test/kotlin/com/suwattekit/SuwatteKitTest.kt`.
4. Verify `./gradlew :test --tests "com.suwattekit.SuwatteKitTest"` passes.
5. Open a Pull Request.

---

## License

Licensed under the **Apache License 2.0**. See [LICENSE](https://github.com/verizonkert/suwatte-kit/blob/main/LICENSE) for the full text.
