## Development Setup

- **JDK 17** (`jvmToolchain(17)`)
- **Gradle Wrapper** included (`./gradlew` on macOS/Linux, `.\gradlew.bat` on Windows)

```bash
git clone https://github.com/verizonkert/suwatte-kit.git
cd suwatte-kit
```

---

## Building from Source

```bash
# Compile, run tests, and build JAR + sourcesJar + javadocJar
./gradlew build

# Publish com.github.verizonkert:suwatte-kit:0.1.0 to ~/.m2/repository
./gradlew publishToMavenLocal
```

---

## Running Tests

`suwatte-kit` includes three test suites:

| Test Suite | Command | What It Tests |
| :--- | :--- | :--- |
| **`SuwatteKitTest`** | `./gradlew :test --tests "com.suwattekit.SuwatteKitTest"` | `sources.json` & `runners.json` parsing, mock `SourcePackage`, `SuwatteWebViewBridge`, and live `STTPackage.Target`. |
| **`SuwatteResponsibilitiesTest`** | `./gradlew :test --tests "com.suwattekit.SuwatteResponsibilitiesTest"` | `SuwatteExtensionValidator`, persistent/encrypted stores, `SuwatteResourceCache`, JS timeout + VM reset, resume downloads, and `SuwatteDownloadQueue`. |
| **`AllSourcesSmokeTest`** | `./gradlew :test --tests "com.suwattekit.AllSourcesSmokeTest"` | Live smoke tests across 140+ extensions (requires internet). |

---

## Debugging Tips

- **JS Errors & Stack Traces**: Uncaught JS errors and timeouts throw `SuwatteRuntimeException(sourceId, message, cause)` with the JS `message` and `stack`.
- **Console Logs**: `console.log`, `warn`, and `error` inside `.stt` files route through `__sk_log` in `SuwatteJsRuntime.kt`.
- **HTTP Traffic**: Pass an `OkHttpClient` with `HttpLoggingInterceptor` to `SuwatteKitManager` to inspect every request and response made by an extension.

---

## Contributing & License

1. Fork `https://github.com/verizonkert/suwatte-kit` and create a feature branch.
2. Add tests in `src/test/kotlin/com/suwattekit/`.
3. Verify `./gradlew :test --tests "com.suwattekit.SuwatteKitTest" --tests "com.suwattekit.SuwatteResponsibilitiesTest"` passes.
4. Open a Pull Request.

Licensed under the **Apache License 2.0**. See [LICENSE](https://github.com/verizonkert/suwatte-kit/blob/main/LICENSE).
