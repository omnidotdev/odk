---
"@omnidotdev/odk": patch
---

Patch the Rust CLI's dependencies against new RUSTSEC advisories:

- Upgrade the WASM plugin runtime (extism 1.41 to 1.42, pulling wasmtime 49.0.5 to 50.0.4), clearing the Cranelift, guest-to-host crash, and WASI sandbox advisories published since the last update.
- Bump `serde_json`, `url`, `cookie`, and `rustix` to patched versions, and move off the yanked `serde` and `pin-project-lite` releases.
