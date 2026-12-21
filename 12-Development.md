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
- **Thread-Affine QuickJS Safety**: Every `SuwatteJsRuntime` owns a single-thread daemon executor + `Mutex` + `callTimeoutMs` with automatic VM reset (`resetVmAfterFailure()`).
- **Persistent & Encrypted Storage**: `DiskSuwatteStoreProvider` persists `ObjectStore` (`object_store.json`) and AES-256-GCM encrypted `SecureStore` (`secure_store.enc`) across app restarts.
- **Decoupled WebView**: `SuwatteWebViewBridge` is an optional interface so Android hosts can plug in `android.webkit.WebView` without polluting the JVM core.
- **Dual-Generation Compatibility**: Supports both `@suwatte/toolchain` (`SourcePackage` / `sources.json`) and legacy `@suwatte/daisuke` (`STTPackage.Target` / `runners.json`).

---

## Testing

### Unit & Integration Tests (`SuwatteKitTest`)
```bash
./gradlew :test --tests "com.suwattekit.SuwatteKitTest"
```
Covers `sources.json` & `runners.json` parsing, mock `SourcePackage` execution, `SuwatteWebViewBridge`, and live `STTPackage.Target` verification.

### Responsibility & Reliability Tests (`SuwatteResponsibilitiesTest`)
```bash
./gradlew :test --tests "com.suwattekit.SuwatteResponsibilitiesTest"
```
Covers `SuwatteExtensionValidator` (SHA-256, dry-run bootstrap, version comparison), `DiskSuwatteStoreProvider` (JSON & AES-256-GCM encryption), `SuwatteResourceCache` (TTL & HTTP cache), `SuwatteJsRuntime` timeout + VM reset recovery, `SuwatteChapterDownloader` resume, and `SuwatteDownloadQueue` (concurrency, pause, resume, retry, cancel).

### Multi-Repository Smoke Tests (`AllSourcesSmokeTest`)
```bash
./gradlew :test --tests "com.suwattekit.AllSourcesSmokeTest"
```
Tests bootstrapping, filter/sort inspection, and live delegate execution across 140+ extensions.

---

## Debugging

- **Structured Runtime Errors**: All JS and timeout errors throw `SuwatteRuntimeException(sourceId, message, cause)` including `e.message` and `e.stack`.
- **Console Hook**: `console.log/info/warn/error/debug` in JS route to `__sk_log` in `SuwatteJsRuntime.kt`.
- **Network Inspection**: Pass a custom `OkHttpClient` with an OkHttp `EventListener` or `HttpLoggingInterceptor` to `SuwatteKitManager` / `SuwatteJsRuntime`.

---

## Contributing

1. Fork `https://github.com/verizonkert/suwatte-kit`.
2. Create a feature branch (`git checkout -b feat/my-change`).
3. Add or update unit tests in `src/test/kotlin/com/suwattekit/`.
4. Verify `./gradlew :test --tests "com.suwattekit.SuwatteKitTest" --tests "com.suwattekit.SuwatteResponsibilitiesTest"` passes before opening a pull request.
5. Open a Pull Request.

---

## License

Licensed under the **Apache License 2.0**. See [LICENSE](https://github.com/verizonkert/suwatte-kit/blob/main/LICENSE) for the full text.
