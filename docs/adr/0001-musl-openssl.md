# 0001 Build OpenSSL from source on musl

Accepted

The Linux runners use glibc. The native TLS backend used by `ureq` cannot link against the host OpenSSL when building the x86_64 and ARM64 musl archives.

Enable the `vendored` feature of `native-tls` only for Linux musl. Cargo unifies this feature with the dependency used by `ureq`. CI and release builds both use the pinned OpenSSL sources from `Cargo.lock`.

A separate OpenSSL sysroot per architecture would add toolchain maintenance to both workflows. Building from source costs extra compile time and requires reviewing updates to `openssl-src` when OpenSSL fixes ship. Revisit this choice if the runners provide musl sysroots or the HTTP client changes its TLS backend.
