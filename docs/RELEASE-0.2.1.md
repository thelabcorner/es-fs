# ESFS v0.2.1 — ESB64 v3 composition

Recompose the native ESFS facade with ESB64 1.4.0 and ESPACK 0.5.1. The accelerator identity comes from the upstream manifest, rather than a hardcoded v2 filename. A mismatch between upstream package, manifest and DLL is rejected.

Native ESFS code and pinned ABI inputs are unchanged from v0.2.0; the release reuses the byte-identical published ESFSNative.dll (SHA-256 ea1ff1029e6128e59d4bd6f2011e27ee4b8d05433fc23bae9a21aa5dc35f3ed4). TypeScript/ESTC verification, 14 unit tests, manifest contract and both live Illustrator 31.0.1 accelerator probes passed, including binary copy, ownership, detach and readoption. No new native performance claim.
