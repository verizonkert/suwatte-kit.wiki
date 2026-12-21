# 12. Development

## Development Setup

- **JDK 17** (`jvmToolchain(17)`)
- **Gradle Wrapper** included (`./gradlew` / `gradlew.bat`)

```bash
git clone https://github.com/verizonkert/suwatte-kit.git
cd suwatte-kit
```

---

## Building from Source

Build the JAR, sources JAR, and javadoc JAR, or publish locally:

```bash
./gradlew build
./gradlew publishToMavenLocal
```

---

## Project Architecture

The library is intentionally minimal and modular:
- **Zero Android SDK dependency** in the core library (`kotlin("jvm")`), making it usable in Android apps, desktop JVM apps, CLI tools, and backend services.
- **Single-thread QuickJS confinement** (`Executors.newSingleThreadExecutor`) + `Mutex` per `SuwatteJsRuntime` prevents cross-thread QuickJS crashes.
- **Pluggable WebView** via `SuwatteWebViewBridge` keeps `android.webkit.WebView` decoupled from the core JVM module.

---

## Testing

Run the unit and integration test suite:

```bash
./gradlew :test --tests "com.suwattekit.SuwatteKitTest"
```

Run the multi-repository smoke tests (requires internet access):

```bash
./gradlew :test --tests "com.suwattekit.AllSourcesSmokeTest"
```

---

## Debugging

- **JS Stack Traces**: Uncaught JS errors include both `e.message` and `e.stack` in the thrown Kotlin `RuntimeException`.
- **Console Logs**: `console.log`, `console.info`, `console.warn`, `console.error`, and `console.debug` inside extensions route through `__sk_log` in `SuwatteJsRuntime.kt`.
- **HTTP Inspection**: Pass a custom `OkHttpClient` with `HttpLoggingInterceptor` or an event listener to `SuwatteKitManager` / `SuwatteJsRuntime`.

---

## Contributing

1. Fork the repository and create a feature branch.
2. Keep changes focused and add unit tests in `src/test/kotlin/com/suwattekit/SuwatteKitTest.kt`.
3. Verify `./gradlew :test --tests "com.suwattekit.SuwatteKitTest"` passes before opening a pull request.

---

## License

`suwatte-kit` is licensed under the **Apache License 2.0**. See `LICENSE` in the repository root for full terms.
