# ESFS Developer Guide

ESFS provides synchronous File and Folder I/O for Adobe ExtendScript (ES3) with explicit contracts for text, binary, directory, copy, rename, and replacement operations. It wraps Adobe's File and Folder objects while making encoding, byte handling, error propagation, and replacement behavior predictable.

## Key Semantics Callers Must Get Right

**Text vs Binary**
- Use readText/writeText/appendText for strings. Defaults to UTF-8. Custom encodings are validated once per facade. lineFeed option controls output (default Unix; accepts Unix/Windows/Macintosh).
- Use readBinary/writeBinary/appendBinary for byte data. The string must contain only code units 0x00–0xFF. BINARY mode is forced; BOM detection by the host is corrected by seeking to byte zero.
- Text methods reject BINARY encoding to prevent silent truncation. Binary methods ignore lineFeed.

**Replacement**
- writeTextReplace and writeBinaryReplace perform best-effort atomic replacement via a sibling staging file. The original target (if present) is renamed to a backup, the stage is published, and the backup is cleaned up.
- Returns ReplaceResult with committed, atomicity ("best-effort"), durability ("close-confirmed-only"), previousTargetMoved, backupRemoved, and optional backupPath.
- Aliases/shortcuts are rejected. On failure, rollback is attempted; cleanupError or rollbackError fields provide detail.

**Errors**
- All failures throw ESFSError (with name, message, operation, path, detail, optional cause/cleanupError/rollbackError). Host errors from File/Folder are wrapped with the original .error string.
- Native methods (when loaded) throw plain Errors containing Win32 codes from lastError().

**Limits**
- Binary strings limited to 0x00–0xFF code units.
- Sibling staging tries 8 unique names before failing.
- Native fileSize limited to Number.MAX_SAFE_INTEGER (2^53-1).
- Encoding cache holds one custom non-UTF-8 encoding at a time.
- Directory creation is single-level (createDirectory) or parent-walking (ensureDirectory returns count of folders created).

**Commands**
- npm run build (core + JSX facade + types)
- npm run build:accel (adds ESPACK accelerator with native)
- npm run native:build (builds Windows DLL)
- npm test (portable Node tests)
- npm run verify (full typecheck/build/static/live checks)
- npm run release:gate (complete validation including live Illustrator probes)

**Exports and Public API**
The primary export is the ESFS object (attached to $.global.ESFS in JSX or returned by createESFS(adapter)).

Core methods:
- encodingAvailable(name)
- fileExists(path), folderExists(path)
- statFile(path), statFolder(path) — return kind/exists + metadata when present
- readText(path, {encoding?}), writeText(path, text, {encoding?, lineFeed?}), appendText(...)
- readBinary(path), writeBinary(path, bytes), appendBinary(...)
- writeTextReplace(path, text, options), writeBinaryReplace(path, bytes) — return ReplaceResult
- copyFile(source, destination)
- renameFile(path, newLeafName) — leaf name only, no separators
- removeFile(path), removeEmptyDirectory(path) — non-recursive
- createDirectory(path), ensureDirectory(path) — returns folders created
- listDirectory(path, mask?) — passes through Folder.getFiles()

Native (opt-in via ESFS.native.load() or accelerator):
- load(path?), status(), unload()
- fileExists(file), fileSize(file), copyFile(source, destination)

Factory: createESFS(PathAdapter) for custom path handling (default Adobe adapter provided).

All paths are passed unchanged to File/Folder constructors. No normalization occurs inside ESFS.

See README.md for installation from GitHub releases (ESFS.jsx, ESFS.accel.jsx, or esfs-core.esm.mjs for Node). The accelerator self-registers with ESPACK when present but does not replace default Adobe methods.