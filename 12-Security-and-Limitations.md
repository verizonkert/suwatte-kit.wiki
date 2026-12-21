## Sandboxed JavaScript Execution

`suwatte-kit` runs every `.stt` extension inside an isolated **QuickJS** virtual machine:
- **No Filesystem or Process Access**: Extensions cannot read/write arbitrary files, spawn processes, or access `java.io` / `android.*` APIs. They can only call the host bridges explicitly registered in `SuwatteJsRuntime`.
- **Per-Extension Store Isolation**: Each `sourceId` receives its own `ObjectStore` and `SecureStore` backed by `<extensionsDir>/<sanitizedSourceId>/`.
- **AES-256-GCM Encryption for `SecureStore`**: When `persistStores = true` (default), `DiskSuwatteStoreProvider` encrypts `secure_store.enc` using `AES/GCM/NoPadding` (12-byte random IV, 128-bit auth tag) and a 256-bit AES key in `.suwatte_keystore`.

---

## Script Validation & Integrity

`SuwatteExtensionValidator` protects your app before and after installation:
- **Size Limit**: Rejects `.stt` scripts larger than **16 MB** (`MAX_SCRIPT_BYTES`).
- **SHA-256 Checksum**: Every install computes and saves `source.sha256`. Pass `expectedSha256` to `installFromRemote(...)` / `installFromScript(...)` to enforce a known checksum, and call `manager.verifyIntegrity(installed)` to detect tampering or corruption on disk.
- **Bootstrap Dry-Run**: Pass `verifyRuntimeBootstrap = true` to verify the `.stt` script boots cleanly in QuickJS before saving it.

---

## Timeout & Hung-Script Protection

Malicious or buggy `.stt` scripts (for example, an infinite `while (true) {}` loop or stalled `Promise`) cannot permanently freeze a runtime:
- `callTimeoutMs` (default `DEFAULT_CALL_TIMEOUT_MS`) cancels any JS call that runs too long.
- `resetVmAfterFailure()` destroys the wedged QuickJS VM and executor and spins up a fresh instance, throwing `SuwatteRuntimeException`.

---

## Known Limitations

| Area | Limitation | Workaround / Notes |
| :--- | :--- | :--- |
| **`"use webkit"` Extensions** | Require a browser engine | Pass a `SuwatteWebViewBridge` (e.g. `AndroidWebViewBridge`) to `SuwatteKitManager`. |
| **Cloudflare / Anti-Bot Sites** | Target site may return HTTP 403 / 503 | Use a custom `OkHttpClient` with cookies/headers or a `SuwatteWebViewBridge`. |
| **Sign-In Extensions** | Require account credentials | Populate session tokens in `ObjectStore` / `SecureStore`. |
| **Unshimmed Node Packages** | Rare `.stt` files calling `require()` on other npm packages | Built-in shims cover `cheerio`, `moment`, `he`, `crypto-js`, and `@suwatte/daisuke`. |
