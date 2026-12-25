# Changelog

## 0.2.2 (2026-12-23)

**Fixes**
- `eject` turned CRLF (and a lone CR) in inlined text into LF, so building
  the ejected template did not give back the same bytes. CR is now escaped.
- `eject` wrote a `name`, `src` or `symlink` containing `&` as a plain JSX
  attribute, where an HTML entity such as `&amp;` is decoded: `a&amp;b.txt`
  came back as `a&b.txt`. Such values are now written as `{"..."}`.

**Dependencies**
- #47: `minimatch` `^10.0.0` -> `^11.0.22` and `glob` `^13.0.6` -> `^15.0.10`,
  clearing the `npm audit` findings for both. The same patterns matched the
  same files in our comparison, but `glob` 15 can return them in a different
  order, which shows in `glob()`/`useCollection()` results and in the entry
  order of `<Dir from>`. fileable does not sort them; sort in the template if
  order matters. `minimatch` 11 also changes matching in some edge cases.
- `node-html-parser` `^9.0.4` -> `^9.0.23`, which moves to `css-select` 7 and
  clears the `npm audit` findings for `domutils`, `css-what` and `css-select`.

## 0.2.1 (2026-11-10)

**Fixes**
- #44 (PR #45): `fileable watch` could ignore an edit as stale. It dropped
  an event when the file's mtime wasn't newer than the moment the last build
  started (`Date.now()`); on Linux the filesystem clock can lag that by a
  few ms, so an edit saved right after a build started (e.g. straight after
  a fast failed build) was ignored until the next edit, and so was any edit
  carrying an older mtime (`cp -p`, archive extraction). Edits made during
  the first build were never seen at all. Watch now compares file content
  (size and SHA-256) with what was last recorded, holds events that arrive
  mid-build until the build is done, and ignores every path any build in the
  session wrote. This also fixes the flaky watch test on ubuntu CI.

## 0.2.0 (2026-11-10)

A minor release: it adds the machine interface (#25) and closes five
security holes, several of which change what fileable accepts or how it
fails. Details for each item are in the sections below.

**Security fixes**
- #28 (PR #30): `<Dir src decode="zip">` could write outside the output
  directory (zip-slip).
- #31 (PR #33): the loose writer could write outside `outDir` through
  `../` names, `<Rm>` targets, existing symlinks/junctions or hard links,
  and case/normalization collisions.
- #32 (PR #37): `decode="zip"`/`"wbn"` had no limit on decompressed size
  (zip bombs).
- #34 (PR #38): `fileable clean` removed whatever paths the lock file
  listed, including outside its directory and through symlinks.
- #35 (PR #39): names that are only hazardous on Windows (reserved device
  names, `:` streams, trailing dots/spaces) were accepted.

**Behaviour changes to check when upgrading**
- CLI exit codes are by class now (1 build failed, 2 usage/manifest, 3
  template couldn't load, 5 permission denied), not always 1; unknown
  options are usage errors; text-mode errors are one line with a code (#25).
- Every `FileableError` has a stable `code`, among them `E_UNSAFE_ENTRY`
  (unsafe archive entry), `E_UNSAFE_PATH` (unsafe output path),
  `E_ARCHIVE_LIMIT` (decode size limit) and `E_PATH_CONFLICT`
  (case/normalization collision) (#25, #28, #31, #32).
- Output paths that climb out of `outDir`, and writes through links that
  lead outside it, now throw instead of writing (#31).
- Paths differing only in case or Unicode normalization now throw on every
  platform instead of the last write winning on macOS/Windows (#31).
- Replacing a file that is a symlink or hard link replaces the link with a
  regular file instead of writing through it (#31).
- Under `node --permission`, `outDir` needs `--allow-fs-read` as well as
  `--allow-fs-write` (#31).
- `decode="zip"`/`"wbn"` refuse archives over 1 GiB total, 100,000 entries,
  256 MiB per entry, or a compression ratio over 100 by default;
  configurable (#32).
- `fileable clean` fails with `E_UNSAFE_PATH` and removes nothing if any
  lock-file entry is unsafe (#34).
- Names such as `aux.js`, `con.ts`, `nul.txt`, `a:b` or `notes.` are now
  refused on every platform (#35).
- `encode="wbn"` percent-encodes names and `decode="wbn"` decodes them; a
  `.wbn` from 0.1.1 or earlier with a literal `%` or `?` in a name no
  longer decodes (#20).
- `encode="zip"` keeps an entry named `__proto__` (it was dropped), and its
  entries now use data descriptors (#36).


### Security
- **`<Dir src decode="zip">` could write outside the output directory
  (zip-slip, #28, PR #30).** Entry names were used as file names unchecked, so an
  entry named `../../escaped.txt` was written two levels above the `<Dir>`.
  Every entry name is now checked before any is used, with the same rule
  `decode="wbn"` uses (one shared helper, `src/archive-path.ts`): a `..`
  segment, an absolute path (`/x`, `//server/share`), a drive letter (`C:x`,
  `C:/x`), a backslash, a control character including NUL, an empty or `.`
  segment, or a segment of only dots and spaces (`...`, `.. `, which Windows
  trims) is refused, and nothing from the archive is written. Symlink and
  device/FIFO entries (Unix type in the external attributes) and duplicate
  names are refused too; fileable never creates links from an archive.
  Unsafe entries in either decoder now throw the new error code
  `E_UNSAFE_ENTRY` (exit 1) with the reason in parentheses; `E_DECODE` now
  means only that the archive or an entry couldn't be read. The zip central
  directory is read by fileable itself (Zip64 included); fflate is still
  used to inflate.
- **The loose writer could write outside the output directory (#31, PR #33).**
  - A template's own `<File name="../x">`, `<Dir name="..">` or
    `<Rm target="../*">` was joined into the output path and written (or
    deleted) outside `outDir`. Every output path, `<Rm>` target and
    produced archive entry name now gets the `E_UNSAFE_ENTRY` rule after
    joining, and an unsafe one throws `E_UNSAFE_PATH` before anything is
    written. `encode="zip"`/`"wbn"` also check entry names where they write
    the archive.
  - A symlink (or junction) already inside `outDir` was followed: a write
    to `link/file` landed wherever `link` pointed, including a decoded
    archive entry landing on a link an earlier build's `<File symlink>`
    made. Every existing directory a write goes through is now checked with
    `lstat`/`realpath`, and a link that leads outside `outDir` (or dangles)
    throws `E_UNSAFE_PATH`. `<Dir mode>` and `<Rm>` matches are checked the
    same way.
  - Replacing a file that was a symlink or hard link wrote through it to its
    target. The link is now removed and a new regular file written (also
    for a produced `.zip`/`.wbn` and the default lock file), and
    `append`/`prepend` refuse a link leading outside `outDir` or a hard link.
  - Paths differing only in case or Unicode normalization (`A.txt`/`a.txt`,
    NFC/NFD) were one file on macOS/Windows and the last write won. They now
    throw `E_PATH_CONFLICT` on every platform, as does a path inside another
    artifact that is a file, symlink or archive (a decoded `link/x` next to
    `<File name="link" symlink>`).
  - Under `node --permission`, `outDir` now needs `--allow-fs-read` as well
    as `--allow-fs-write`; without it the build stops with `E_ACCESS_DENIED`
    naming the flag.

- **`fileable clean` removed whatever paths the lock file listed (#34, PR #38).**
  The lock file sits in the output directory, so whoever can write there
  (a checked-in or downloaded build output) chose what `clean` deleted,
  recursively: `"../../x"`, an absolute path, or `link/x` through a symlink
  or junction in `[dir]` that leads outside it. Every lock id is now checked
  before anything is removed, with the build's own rule: normalized, then
  the `E_UNSAFE_ENTRY` path rule, then `lstat`/`realpath` (its parent must
  really be inside `[dir]`). One unsafe id fails the whole clean with
  `E_UNSAFE_PATH` (exit 1) and nothing is removed, `--dry-run` included. A
  listed path that is itself a symlink or junction is removed as a link,
  never its target, and a removed directory's links are not followed.

- **Names that are only hazardous on Windows were accepted (#35, PR #39).** A
  reserved device name (`CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`,
  `COM0`-`COM9`, `LPT0`-`LPT9`, superscript `COM¹`-`³`/`LPT¹`-`³`; any case,
  with any extension, such as `nul.txt`) opened the device on Windows, a
  `:` (`a.txt:stream`) wrote a hidden NTFS alternate data stream, and a
  trailing dot or space (`a.txt.`, `dir `) was trimmed by Win32, so `a.txt.`
  and `a.txt` were one file and got past the `E_PATH_CONFLICT` fold. The
  shared path rule (`src/archive-path.ts`) now refuses all three on every
  platform, for template names and `<Rm>` targets (`E_UNSAFE_PATH`), names
  `encode="zip"`/`"wbn"` would write (`E_UNSAFE_PATH`), and entries
  `decode="zip"`/`"wbn"` read (`E_UNSAFE_ENTRY`), and lock-file ids
  `fileable clean` reads (`E_UNSAFE_PATH`), with the reasons
  `reserved-name`, `alternate-stream` and `trailing-dot-or-space`.
  **Behaviour change:** a template that names a file `aux.js`, `con.ts` or
  `notes.` now fails on Linux and macOS too; rename it.

- **`<Dir src decode="zip"|"wbn">` had no limit on decompressed size (zip
  bombs, #32, PR #37).** A small archive could inflate to gigabytes in memory. Each
  archive now has four limits, enforced while inflating: `maxBytes` (total
  uncompressed, default 1 GiB), `maxEntries` (default 100,000),
  `maxEntryBytes` (default 256 MiB) and `maxRatio` (uncompressed /
  compressed past the first 1 MiB, default 100). Crossing one throws the new
  code `E_ARCHIVE_LIMIT` (exit 1) and nothing from the archive is written.
  A zip's entry count and declared sizes are checked before reading, and
  its entries are inflated in 16 KiB steps with the real output counted, so
  a lying declared size doesn't help; nothing is preallocated from a
  declared size any more. A `.wbn` is gunzipped with `maxOutputLength`.
  Configure with the `<Dir decodeLimits>` prop, the `decodeLimits` render
  option, the manifest's `"decodeLimits"`, or `--max-decoded-bytes`,
  `--max-decoded-entries`, `--max-entry-bytes` and
  `--max-compression-ratio`. `DEFAULT_DECODE_LIMITS` and the `DecodeLimits`
  type are exported.

### Added
- **Machine interface for desktop apps (#25).** Full reference:
  `docs/machine-interface.md`.
  - `--json` on `build`, `watch`, `clean`, `eject`, `manifest` and
    `--version`: NDJSON events on stdout, nothing else (a template's own
    `console.log` goes to stderr). Envelope `{"v":1,"event":...,"time":...}`
    and the shared events (`warning`, `error` with `fatal`, `reloading`,
    `stopping`, `stopped`) match `@johnhenry/servable` and
    `@johnhenry/hostable`. Build events: `start`, `file`
    (written/unchanged/skipped/removed with kind, encode, hash), `done`
    (counts, `buildHash`, output shape), `watching`.
  - Stable error codes on every `FileableError` (`code`), in text and JSON,
    with `ERROR_CODES` and `describeError()` exported. Warnings carry codes
    too (`E_WARN`, `E_SYMLINK_FALLBACK`, `E_RM_NO_MATCH`,
    `E_CACHE_UNREADABLE`, `E_VARS_IGNORED`, `E_WATCH`).
  - `fileable watch [template]`: debounced rebuilds on change using the
    lock-file cache; a broken template is reported and watching continues;
    templates and partials are re-imported fresh.
  - `.ts`/`.mts` templates load directly (Node 26 type stripping).
    `.tsx`/`.jsx` load without a compile step when the project has
    `typescript` 5.x/6.x or `esbuild`; otherwise `E_JSX_COMPILER`. No new
    dependency: the compiler is the project's own. In the CLI,
    `@johnhenry/fileable` imports from a template always resolve to the
    running fileable.
  - Runs under `node --permission`: a missing `--allow-fs-write` for the
    output directory, or `--allow-child-process` for `cmd`, is reported up
    front as `E_ACCESS_DENIED` (exit 5) naming the flag; an unreadable lock
    file is an `E_CACHE_UNREADABLE` warning instead of a silent full rebuild.
  - Project manifest: `fileable.config.json` or package.json `"fileable"`
    (`template`, `outDir`, `cwd`, `vars`, `encode`, `strict`, `cache`,
    `lockFile`, `ipfsGateway`, `watch`), used by `build`/`watch`/`clean`
    with no template, plus `fileable manifest`. `allowExec` is rejected as
    a manifest key.
  - `render()` options `onWarning` and `encode`; the summary adds `outputs`,
    `warningDetails` and `buildHash`. CLI flags `--project`, `--encode`,
    `--json`, `--debounce`, `--version`.

### Fixed
- **Docs: granting write to an output directory that doesn't exist yet.** Node 26's
  permission model needs `--allow-fs-write=<out>/*` (or the directory created
  first); a plain `--allow-fs-write=<out>` fails on the first file. Found while
  testing the packed 0.2.0 tarball; documented in docs/machine-interface.md and
  the README.
- **The installed CLI did nothing when run through npm's bin link (#41, PR #42).**
  `node_modules/.bin/fileable`, `npx fileable` and a global install start
  the CLI through a symlink, and the "am I the entry point" check compared
  that link's path with the module's real URL, so they never matched:
  nothing ran and the exit code was 0. Running `dist/bin/fileable.js`
  directly worked. The check now compares real paths. Affected every
  release since the CLI was added.
- **`encode="zip"` silently dropped an entry named `__proto__` (#36, PR #40).** The
  archive was built with fflate's `zipSync()`, which takes a plain object
  keyed by entry name, so `<File name="__proto__">` set the object's
  prototype instead of adding a key and was missing from the `.zip`. The
  writer now uses fflate's streaming `Zip` class (`ZipDeflate` for files,
  `ZipPassThrough` for directory entries), which takes each name
  explicitly, so every entry is kept. Entries now carry a data descriptor
  (general-purpose flag bit 3), as fflate's streaming writer always does;
  sizes and CRCs are still in the central directory, and fileable's own
  `decode="zip"` (and other extractors) read them as before. No new
  dependency.
- **`encode="wbn"` file names with `#`, `?` or `%` (#20).** Each path segment
  is now percent-encoded the way `@johnhenry/packfile`'s `toWebBundle()` does
  it. Before, a `#` in a name made the render throw, and packfile's
  `fromArchive()`/`createRouter()` dropped names with `?` or `%`.
- **`<Dir src decode="wbn">` returned encoded names (#20).** Entry URLs are now
  percent-decoded, so `a b.txt` and `ü.txt` come back as themselves instead of
  `a%20b.txt` and `%C3%BC.txt`. Entries are stripped against the root of the
  bundle's primary URL, as packfile 0.2.x does. An entry that isn't a safe
  relative path (an encoded or raw `..`, absolute path, backslash, control
  character, query/fragment, malformed escape, or a URL outside that root)
  now throws a `FileableError` naming the entry and the reason; before, it
  was passed through as the file name. A `.wbn` written by fileable 0.1.1 or
  earlier that holds a name with a literal `%` or `?` now fails to decode
  for the same reason (packfile never read those entries either).

### Changed
- **CLI exit codes are now by class (#25):** 1 build failed or internal
  error, 2 usage/manifest error, 3 template couldn't be loaded, 5 denied by
  Node's permission model. Before, every failure exited 1; scripts that
  test for exactly 1 need updating. Unknown `--options` and missing option
  values are now usage errors (before, an unknown option was taken as a
  positional argument). Text-mode errors are now one line,
  `fileable: error <CODE>: <message>`, plus `caused by:` lines, instead of
  a printed stack.
- `--strict`'s symlink-copy refusal on Windows now throws a `FileableError`
  (`E_SYMLINK`) instead of a plain `Error` (#25).
- **Faster loose writes and warm (lock-cache) runs at large sizes (#22, #23).** The
  loose writer creates each distinct directory once instead of once per file
  and writes up to 64 files at a time; the warm-path "is this unchanged output
  still on disk" checks run 64 at a time too. Output bytes, modes, symlinks
  (and the Windows copy fallback), every `onConflict` mode, `--strict`,
  dry-run, the lock file, and the order of `written`/`skipped`/`warnings` are
  unchanged; operations on paths that are one file on a case-insensitive
  filesystem stay in tree order. When a write fails, the first failing
  artifact in tree order is still the error reported; in-flight writes finish
  first, and some artifacts after the failing one may already be written
  (documented in the README). `<Rm>` removals stay sequential. New
  `npm run bench` (not part of `npm test`): at 10,000 files, loose cold
  1,180 ms -> 530 ms, warm 296 ms -> 240 ms on macOS.

### Tests
- `test/packfile-interop.test.ts` now also renders names with `#`, `?`, `%`,
  `%41`, spaces, reserved characters and non-ASCII (one nested under a
  directory with a space) and checks them against `@johnhenry/packfile` 0.2.2:
  exchange URLs, `fromArchive()` with nothing skipped, `createRouter()` and
  `createWebBundleRouter()` (with its johnhenry/packfile#35 decode fix) by `Request` and by
  string, and fileable's own `decode="wbn"` on both fileable- and
  packfile-written archives. The `@johnhenry/packfile` devDependency floor is
  now `^0.2.2` (#20).
- Test HTTP servers now listen on `127.0.0.1`, the address their requests go
  to, through a shared `test/local-server.ts` helper (`examples/05-ipfs-src/run.mjs`
  too). `listen(0)` with no host bound `::`, so another process holding the
  same port on 127.0.0.1 could answer instead: the intermittent 404 in
  `markdown-tag.test.ts`. `test/local-server.test.ts` fails if a test or that
  example calls `listen()` without a host again (#24).
- `test/packfile-interop.test.ts` checks the README's Family claim that
  `<Dir encode="wbn">` output is directly readable by `@johnhenry/packfile`:
  `fromArchive()` yields exactly the loose render's paths and bytes (HTML,
  CSS, a 0-255 binary, a nested dir), and `createRouter()` serves a page, the
  binary and a 404. `@johnhenry/packfile` is a devDependency only; it is not
  in `dependencies` or the published tarball (#19, #21).

## 0.1.1 (2026-10-12)

### Fixed
- Binary (`Uint8Array`/`ArrayBuffer`) JSX children now throw a clear error
  instead of being silently written as comma-joined numbers; pass binary content
  via `<File base64={...} />` (#13).
- A Fragment nested in `<File>` no longer drops its text children (e.g. a
  leading `<!doctype html>`) (#14).
- Attribute values now also escape `<` and `>` (#15).

## 0.1.0 (2026-10-11)

### Added
- **`toFiles(tree, options?)` -> `Promise<Files>` in `@johnhenry/fileable/browser`
  (and the main entry for parity).** Runs Build -> Resolve -> Layout in the
  browser-safe pipeline and returns `{ relativePosixPath: string | Uint8Array }`
  (text as `string`, binary as `Uint8Array`), so a browser app can use fileable
  JSX as a template format and get real bytes (`plan()` only reported paths and
  hashes). `encode="zip"`/`"wbn"` throw a clear "not supported in the browser"
  error; `onConflict` and `<Rm>` act on an optional in-memory `existing: Files`;
  symlinks materialize as copies; directories are implied by paths.
- **JSX-free builders `h(type, props, ...children)`, `dir(name, children, props?)`,
  `file(name, content, props?)`, `rm(target, props?)`**, plus `Fragment`, exported
  from `./browser` and the main entry.
- **Output path safety in `toFiles()`:** empty, absolute, drive-letter, `..`,
  backslash, and NUL paths throw `unsafe output path`.
- `test/browser-bundle.test.ts` now also bundles `toFiles` + builders with
  esbuild `platform: "browser"` (zero `node:*` specifiers) and runs the bundle
  with `process`/`Buffer`/`require` removed from the global scope.

## 0.0.4 (2026-09-26)

### Fixed
- **`linkTo()`/`warn()`/`markdownToHtml()`/`drainBuildContext()` are now
  reachable from `@johnhenry/fileable/browser`, and `api.ts` no longer
  drags `glob` into a browser bundle just by being imported (closes #8).**
  `@johnhenry/fileable/browser` (0.0.3, #6) covers Build -> Resolve ->
  Layout -> Hash, but four runtime-API helpers callers reasonably expect
  alongside it -- `linkTo`/`warn` (`api.ts`), `markdownToHtml`
  (`markdown.ts`), `drainBuildContext` (`context.ts`) -- were only
  reachable by importing each file directly by path, not from `./browser`
  itself. Worse, importing `linkTo`/`warn` that way still pulled in trouble:
  `api.ts` imported `glob` at module load time (for `useCollection()`'s
  use of it), and `glob` itself imports `node:events`/`node:fs`/
  `node:path`/`node:url` -- so a bundler targeting the browser either
  hard-failed to resolve those (esbuild `--platform=browser`) or silently
  replaced them with empty modules (Vite), even though `linkTo`/`warn`
  don't touch `glob` at all. Reported from real friction: found while
  updating ORRERY's JSX Studio room to 0.0.3, which had to work around it
  with a scoped Vite plugin stubbing `glob` out by hand.
  - `src/api.ts`: `glob` is no longer imported at module scope. Both
    `glob()` and `useCollection()` (the only two functions that actually
    need it) now load it lazily, at call time, via
    `process.getBuiltinModule("node:module")` + `createRequire(...)("glob")`
    -- a plain runtime function call where `"node:module"`/`"glob"` only
    ever appear as ordinary strings, not a static `import`/`require()`
    specifier a bundler's resolver can see. This was checked, not assumed:
    a straight `await import("glob")` nested inside the same function
    *still* failed the exact same way, because esbuild eagerly resolves a
    dynamic `import()`'s target for code-splitting purposes regardless of
    whether the enclosing function ever runs; the `process.getBuiltinModule`
    lookup bundles clean in both the tree-shaken-away case (a bundle that
    never references `useCollection()`/`glob()`) and the
    retained-but-never-called case (one that imports them but never runs
    them in a browser) -- both verified directly against real
    `esbuild --platform=browser` output. `glob()`/`useCollection()`
    themselves stay fully synchronous, unchanged Node behavior --
    `test/api.test.ts` needed zero changes.
  - `src/browser/index.ts` now re-exports `linkTo`, `warn` (from `../api.js`,
    now safe to import from a browser bundle per the above),
    `markdownToHtml` (from `../markdown.js` -- which never had a Node-only
    import problem in the first place; it was only unreachable from
    `./browser` by omission) and `drainBuildContext` (from `../context.js`,
    likewise). `glob()`/`useCollection()` are deliberately still **not**
    re-exported here -- both genuinely need the real `glob` npm package
    (itself `node:fs`-backed, no browser equivalent) and would throw
    immediately if called from an actual browser regardless of how they're
    loaded.
  - Verified for real, end to end, not just by code inspection: built and
    `npm pack`ed the package, installed the tarball into a scratch app
    alongside real `esbuild`/`vite`, bundled a scratch entry importing all
    four fixed exports (plus the pre-existing `plan()`) from
    `@johnhenry/fileable/browser` with both `esbuild --platform=browser
    --bundle` and `vite build`, confirmed zero `node:*` specifiers in
    either output, then actually executed both bundles inside a Node `vm`
    sandbox exposing no Node builtins (`console`/`TextEncoder`/
    `TextDecoder`/`crypto`/`fetch`/`atob`/`btoa` only) -- `markdownToHtml()`,
    `warn()` + `drainBuildContext()`, `linkTo()`, and a full `plan()` run
    all executed correctly in both bundles.
  - New regression test, `test/browser-bundle.test.ts`: bundles a scratch
    entry importing the same four exports (plus `plan`) from the compiled
    `dist/src/browser/index.js` with esbuild's real resolver
    (`platform: "browser"`), asserting the bundle has zero errors, zero
    `node:*` specifiers in its output, and that each of the four functions'
    implementations are actually present (not silently dropped). Confirmed
    as a real regression guard, not a tautology: reverting this fix and
    re-running the exact same test reproduces the original failure
    (`No matching export ... for import "linkTo"` / `"warn"` /
    `"markdownToHtml"` / `"drainBuildContext"`, since the pre-fix
    `./browser` entry point didn't export any of them yet); restoring the
    fix makes it pass again.

## 0.0.3 (2026-09-26)

### Added
- **`@johnhenry/fileable/browser`, a browser-safe entry point covering
  Build -> Resolve -> Layout -> Hash (closes #6).** The Node entry point's
  `layout.ts` imported `node:path/posix` and `hash.ts` imported
  `node:crypto` -- both actually *invoked* unconditionally on every render,
  not just reachable in some branch -- so a bundler targeting the browser
  (Vite, esbuild `platform: "browser"`) either hard-failed to resolve them
  or silently replaced them with empty modules, turning
  `posixPath.join(...)`/`createHash(...)` into runtime crashes even for a
  tree with no `src=`/`cmd` at all. Reproduced for real against the
  pre-fix build: `esbuild --platform=browser` on a scratch app importing
  `build`/`layout`/`hash` from the main entry point fails with `Could not
  resolve "node:path/posix"` / `"node:crypto"` (among others, since the
  main entry's `index.ts` eagerly imports the whole pipeline, `render.ts`
  and `eject.ts` included).
  - `src/posix-path.ts`: a small, dependency-free reimplementation of the
    exact `node:path/posix` subset `layout.ts` uses (`join`/`dirname`/
    `relative`) -- pure string manipulation, no `node:path` import.
    `layout.ts` now imports this instead, for *both* entry points (one
    implementation, not a fork) -- verified against real `node:path/posix`
    output across a wide range of inputs (test/posix-path.test.ts).
  - `src/browser/hash.ts`: the same Stage 4 algorithm as `hash.ts`, using
    `crypto.subtle.digest("SHA-256", ...)` (Web Crypto, standards-track,
    global in browsers and Node >=19) instead of `node:crypto`'s
    `createHash`. Verified byte-identical to `node:crypto`'s digests for
    the same input -- both the raw primitive and the full artifact-hash
    pipeline on an identical tree (test/hash-web.test.ts) -- so a
    `.fileable-lock.json` the Node pipeline wrote stays a valid cache key
    from the browser side too.
  - `src/browser/resolve.ts` + `src/browser/content-util.ts`: the subset of
    Stage 2 (Resolve) that has a real browser equivalent -- `base64`,
    already-in-flight `Promise<string>` `src`, `https://`/`ipfs://` `src`
    (via `fetch`), `<MarkdownHTML>` -- rebuilt on `Uint8Array`/
    `TextEncoder`/`TextDecoder`/`atob` instead of Node's `Buffer` (no
    browser equivalent). A local filesystem `src=` path, a compiled-module
    `src=` import, `<Dir from="glob">`, `<Dir src decode>`, `cmd`, and
    `env://` all throw a clear `FileableError` pointing back at the Node
    entry point instead of silently no-op'ing -- none of those have a real
    browser equivalent (no `fs`/`child_process`/`process.env`).
  - `src/browser/index.ts` exports `plan(tree, options, previousLock?)`:
    runs Build/Resolve/Layout/Hash for real and returns every artifact's
    hash plus a `"new" | "changed" | "cached"` status against
    `previousLock` (a `LockFileShape`, round-trippable via the also-exported
    `toLockFileShape()`) -- without writing anything, not even a lock file
    (there's no filesystem to write one to). Also re-exports `File`/`Dir`/
    `Rm` (`../components.ts`, itself already `node:*`-import-free) so real
    JSX authored against the existing `@johnhenry/fileable/jsx-runtime`
    subpath can be built and previewed using only browser-safe subpaths,
    with zero dependency on the Node-only main entry point.
  - Verified for real, not just by code inspection: packed the built
    package (`npm pack`), installed it into a scratch app, bundled a real
    JSX tree (`<Dir>`/`<File>` from the new `./browser` subpath) with both
    `esbuild --platform=browser` (which hard-fails on any unresolvable
    `node:*` import, unlike Vite's silent-empty-module fallback) and
    `vite build`, confirmed zero `node:*` specifiers in either bundled
    output, then actually executed both bundles in a simulated browser
    window (jsdom, with `fetch`/`crypto.subtle` attached from Node's own
    spec-compliant Web API implementations, since jsdom doesn't implement
    either) -- the tree built, planned, and hashed correctly, and a second
    `plan()` call against the first's own output correctly reported every
    artifact as `"cached"`.
  - Also fixed two latent `Buffer`-global dependencies in the *shared*
    `layout.ts`/`serialize.ts` code (reused by both entry points) that
    would otherwise silently corrupt/crash on the rare "binary `src`
    content with additional inline JSX children" path when fed
    browser-sourced `Uint8Array` content: `layout.ts`'s binary-content
    combine step now does a manual `Uint8Array` concat instead of
    `Buffer.concat`/`Buffer.from` (`fs.writeFile`/`fflate` both already
    accept a plain `Uint8Array`, so this changes nothing for the existing
    Node write path), and `serialize.ts`'s binary-to-text decode now uses
    `TextDecoder` instead of `Buffer#toString("utf8")` (identical output
    for a real `Buffer`, since `TextDecoder` accepts any `ArrayBufferView`).
    `ArtifactNode.content`'s type is widened from `string | Buffer` to
    `string | Buffer | Uint8Array` to match (`Buffer` already *is* a
    `Uint8Array`, so this is a pure widening, not a breaking change).
  - Not supported here, and out of scope for this issue: `linkTo()`/
    `warn()`/`glob()`/`useCollection()` (`../api.ts`) aren't re-exported
    from `./browser` -- `glob()`/`useCollection()` need the real `glob` npm
    package (itself `node:fs`-backed), and splitting `api.ts`'s four
    exports across two entry points wasn't worth the complexity for what
    this issue asked for (a dry-run preview of Build/Resolve/Layout/Hash).
    Stage 5 (Write) itself is, and remains, entirely out of scope for a
    browser environment (see AGENTS.md's Non-goals) -- `plan()` stops
    right before it, by design.

## 0.0.2 (2026-09-22)

### Added
- **EXAMPLE: `src="env://VAR_NAME"` and `<MarkdownHTML>`, two more answers
  to "how easy is it to add a new tag" alongside `ipfs://`/`<IPFS>`.**
  `env://VAR_NAME` is the smallest possible new `src` scheme -- no network,
  no filesystem, just `process.env[varName]`, throwing (not silently
  resolving to empty content) when unset, matching every other `src`
  branch. `<MarkdownHTML name="..." src="...">` is a genuinely new tag
  (its own `RESERVED_TAGS` entry, its own required-`src` validation,
  normalizes to `"file"` the same way `<IPFS>` does) built entirely from
  *existing* pieces: it calls `loadSrc()` itself -- so `src` can be a local
  path, `https://`, `ipfs://`, `env://`, anything the other branches
  already support -- then pipes the result through the pre-existing
  `markdownToHtml()` runtime helper (`markdown.ts`), wiring "load a file,
  then run a transform on it" up as a real primitive instead of something
  called manually. Named `MarkdownHTML`, not `Markdown` -- the tag name
  says what it *produces* (renamed mid-implementation once this ambiguity
  was pointed out, before it shipped anywhere). Binary content or a
  code-module `src` throws a clear error rather than feeding garbage into
  `marked`. Verified for real: `test/markdown-tag.test.ts` exercises all
  three `src` schemes through the actual tag (not just `loadSrc()` in
  isolation), including a full `render()` round-trip writing real
  converted HTML to disk. See README's "Adding a new tag" section.
- **`kind`/`emptyOnly`/`onMissing`/`deletable` on `Rm`.** Closes two real
  gaps: `target` matched files only (`nodir: true`, hardcoded, no way to
  target a directory at all) and stayed completely silent when it matched
  nothing -- both inconsistent with this codebase's own fail-loudly
  convention (`onConflict`/`encode`/`decode` all validate; `Rm` didn't).
  `kind="file" | "dir" | "any"` (default `"file"`, unchanged) lets a target
  match directories, removed recursively unless `emptyOnly` restricts it to
  a real `fs.rmdir()`-style "only if empty" removal (fails loudly with
  `ENOTEMPTY` otherwise, a safety-first default rather than a blanket
  `rm -rf`). `onMissing="ignore" | "warn" | "error"` (default `"ignore"`,
  unchanged) fires when a target ends up removing nothing at all --
  including when every raw match was filtered out by `kind`/`emptyOnly`/
  `deletable`, not only when the glob matched literally zero paths.
  `deletable: (file, context) => boolean | Promise<boolean>` is the
  general escape hatch for any removal criterion the other three don't
  cover (age, size, content, external state, ...), instead of this project
  growing a dedicated attribute per possible criterion -- runs after
  `kind`/`emptyOnly` already excluded non-qualifying matches, with the
  final say over what's actually removed; throwing aborts the build, same
  as any other async prop failure (PRD SS6.2). `file` is `null` when a
  match no longer exists by the time it's processed (almost always: an
  earlier match in the same `<Rm>` removed a parent directory this path
  was inside) -- `deletable` still runs rather than being skipped, so
  custom logic decides for itself whether that's fine or worth failing
  over. Verified deterministically, not left to chance: `test/rm.test.ts`
  triggers the real "parent removed before child is reached" race on
  purpose (confirmed via a real `glob("**")` run that a directory always
  sorts before its own children) rather than hoping to catch it.
  **Two real implementation bugs caught by actual failing tests while
  building this, not just reasoned about**: (1) `fs.rm(path, {recursive:
  false})` was assumed to behave like "remove only if empty" for
  `emptyOnly` -- it doesn't, it refuses *any* directory outright with
  `EISDIR` regardless of emptiness, confirmed directly; fixed by using the
  real API for that (`fs.rmdir()`) instead. (2) A `kind: "dir" | "any"`
  target expanding to `"**"` (like the pre-existing negated-target case
  always has) can match `"."` -- the search root itself -- newly dangerous
  now that a directory match can mean a *recursive* delete, where before
  `nodir: true` made it structurally impossible; `"."` is now explicitly,
  unconditionally excluded from every removal, not subject to `kind`/
  `emptyOnly`/`deletable` at all. Also: directory-vs-file classification
  now uses `lstat` rather than `stat` throughout (a symlink pointing at a
  directory is not itself a directory), the same reasoning `<Dir from>`'s
  own glob matching already established for exactly this distinction.
- **EXAMPLE: `ipfs://<cid>/<path>` support, two ways -- a new URI scheme on
  the existing `<File src>`, and a genuinely new `<IPFS>` primitive.**
  Built to answer "how easy is it to add a new tag", with two real,
  differently-sized answers living side by side rather than one abstract
  claim. `<File src="ipfs://...">` is the smaller one: one more branch in
  `resolve.ts`'s `loadSrc()`, reusing the exact binary-safe content handling
  every other branch (`https://`, local file, code-module import) already
  has. `<IPFS name="..." src="...">` is the genuinely new tag: its own
  `IPFSProps`/`StructuralTag` entry, its own `structural()` factory in
  `components.ts`, its own `RESERVED_TAGS` entry (the bare lowercase
  `<ipfs>` throws, same as `<dir>`/`<file>`/`<rm>`), and its own required-
  `src` validation in `resolve.ts` -- which then relabels the resolved
  node's own `tag` from `"ipfs"` to `"file"`, the same normalize-into-an-
  existing-tag trick `from="glob"` and `<Dir src decode>` already use, so
  `layout.ts`/`hash.ts`/every writer needs zero awareness `"ipfs"` exists.
  Both share one real fetch implementation (`fetchIpfs()`); a new
  `ipfsGateway` `render()`/`resolve()` option (default
  `"https://ipfs.io/ipfs/"`) says which gateway `ipfs://` resolves against.
  A real bug was caught and fixed while building this, not just reasoned
  about: the first `<IPFS>` implementation left `src` on the node after
  relabeling it to `"file"`, so the generic file-`src` handler immediately
  below fetched (and double-combined) the exact same content a second time
  -- caught by an actual failing test (`"<h1>...</h1><h1>...</h1>"`), fixed
  by deleting `props.src` once its own IPFS-specific fetch has consumed it.
  **Also a real, verified finding, not an assumption**: every major public
  IPFS gateway (ipfs.io, dweb.link, w3s.link, nftstorage.link) currently
  rejects a direct server-side fetch with `429`, migrating to browser-only
  service-worker access -- confirmed by actually trying each one, not
  read about. `examples/05-ipfs-src/run.mjs` therefore points
  `ipfsGateway` at a real local HTTP server (same technique
  `test/ipfs.test.ts` uses) rather than a public gateway, and says so.
  See README's new "Adding a new tag" section for the full walkthrough.
- **`src` + `decode="zip" | "wbn"` on `Dir`: the inverse of `encode` -- decodes
  an existing archive back into editable `<File>` children.** Closes a real
  gap: `encode="zip"`/`encode="wbn"` only ever went tree -> archive, with no way
  back into fileable's own pipeline short of shelling out to `unzip` or
  packfile's CLI. Decoded entries are genuinely editable, not a fixed
  passthrough -- each becomes an ordinary `<File>` child (prepended before
  this `<Dir>`'s own explicit children, same rule `from="glob"` already
  follows), and an explicit child sharing a decoded entry's `name` wins
  outright instead of colliding -- the one deliberate exception to this
  codebase's usual "two artifacts on the same path throw" rule, since
  overriding a handful of files from an otherwise-unpacked archive (the
  same relationship Docker's `FROM` + `COPY` layering has) is the actual
  point of this feature. `decode="zip"` uses `fflate`'s `unzipSync`
  (already a dependency, skips directory entries -- paths ending in `/`);
  `decode="wbn"` gunzips then parses via `wbn.Bundle`, using the same
  internal `ARCHIVE_BASE_URL` `encode="wbn"`'s writer uses (now factored into
  a small shared `src/wbn-constants.ts`, used by both sides) so the two are
  true inverses of each other, not just format-compatible. `src`/`decode`
  must be used together (either alone throws), and an unrecognized
  `decode` value throws too, matching `encode`/`onConflict`/`contentMode`'s
  own fail-loudly convention. Verified against real interop, not just internal
  round-tripping: `test/dir-decode.test.ts` decodes archives built directly
  via `fflate`/`wbn` (not produced by this package at all), round-trips a
  real fileable-produced `.zip`/`.wbn` byte-exact (including binary
  content), and exercises the override/add-new-file/directory-entry-
  skipping/validation-error paths end to end through the real `render()`
  pipeline, not just `resolve()` in isolation.
- **`encode="wbn"` on `Dir`: a third container render target, alongside
  `"loose"`/`"zip"`, that materializes a subtree as one `.wbn` file --
  gzip(`application/webbundle`), the format Chrome's Isolated Web Apps are
  built on -- directly readable by `@johnhenry/packfile`'s own
  `fromArchive()`/`createRouter()`/`createWebBundleRouter()` (that package's
  own archive format IS this format).** Implemented via a real, direct
  dependency on `wbn` (the real, Google-maintained package `@johnhenry/
  packfile` itself is built on) -- **not** a dependency on
  `@johnhenry/packfile`. That package isn't published to npm, so depending
  on it directly would mean `npm install @johnhenry/fileable` doesn't
  resolve outside a matching monorepo checkout; `wbn` is a real, published
  package, and producing the exact same byte format only ever needed the
  same underlying library, not the intermediate one. (This package briefly
  did depend on `@johnhenry/packfile` via `file:../packfile` during
  development -- removed once the format itself moved onto `wbn` directly on
  both sides, making the dependency redundant rather than load-bearing.)
  New writer: `src/write/wbn.ts`, parallel to `src/write/zip.ts` (renamed
  from `src/write/archive.ts` -- see naming note below; same
  root/dirty-tracking/skip-on-unchanged logic, generalized: `hash.ts`'s
  `isArchiveRoot` became `isContainerRoot`, and `ArtifactNode.archivePath`
  was renamed to `containerPath` since "which atomic container do I belong
  to" is the same question for a `.zip` root or a `.wbn` root). New
  `src/mime.ts`: a small extension -> Content-Type table (`wbn`'s
  `BundleBuilder.addExchange()` requires one for any non-empty exchange
  body), deliberately the same table and the same `Object.hasOwn()`
  prototype-pollution-safe lookup as `@johnhenry/packfile`'s own
  `lib/mime.mjs`. Nesting `encode="zip"`/`encode="wbn"`/`encode="loose"` inside each
  other (switching container formats mid-tree, or escaping a container back
  to loose) already threw before this change for zip/loose; that guard is
  now generic and covers all three. One real format difference from
  `encode="zip"`: a Web Bundle has no directory-entry concept at all
  (`wbn.BundleBuilder` has no such exchange kind), so an empty `<Dir>`
  inside a `"wbn"` root contributes no entry and isn't recoverable on
  unpack; documented in README rather than worked around, since it's
  inherent to the target format, not a bug.
  **Naming, two renames**: the container values `"archive"`/`"packfile"`
  were renamed to `"zip"`/`"wbn"` -- named after the actual wire format in
  each case, rather than a generic container word (`"archive"` -- which
  archive format?) or a specific ecosystem package name (`"packfile"` named
  this package's own sibling, not the format itself). Then, once `decode`
  was added as `encode`'s real inverse (see above), the prop itself was
  renamed from `as` to `encode` to read as that pair -- `encode` writes a
  tree to an archive, `decode` reads one back, rather than one of the two
  directions being named generically (`as`) and the other specifically
  (`decode`). `src/write/archive.ts` renamed to `src/write/zip.ts`
  (`writeArchives()` -> `writeZips()`) to match. All three old names
  (`as`, `"archive"`, `"packfile"`) are gone outright, not kept as
  deprecated aliases -- pre-1.0, no external consumers yet to preserve
  compatibility for.
- **`base64` prop on `File`, and a matching `binaryMode` option on `eject`.**
  `<File base64="...">` decodes and combines base64-encoded content the same
  way `src`/`cmd` already do (binary-safe, via the existing UTF-8 round-trip
  text/binary detection), combining first in the established order (`base64`
  -> `src` -> `cmd` -> children). Malformed base64 throws (`FileableError`),
  same fail-loudly convention as invalid `onConflict`/`encode`/`join`/
  `contentMode`. On the `eject` side, `binaryMode: "ref" | "base64"` (default
  `"ref"`, unchanged behavior) is a second, independent axis from
  `contentMode`: `contentMode` decides whether a file's content is inlined
  or referenced at all; `binaryMode` decides how *binary* content inlines
  once `contentMode` says it should -- `"ref"` still throws (no safe way to
  put raw bytes in source text), `"base64"` inlines it as `<File base64>`
  instead. Lets `eject --content-mode inline --binary-mode base64` produce
  one fully self-contained source file, with no `src="..."` pointing back at
  the original files, that still round-trips byte-exact through `build()`.
  CLI: `--binary-mode <ref|base64>`. See README's "The three primitives" and
  "`eject`" sections.
- **`Descriptor.tag`'s type widened from `StructuralTag | typeof FRAGMENT |
  string` to `StructuralTag | symbol | string`.** Enables literal
  `<Dir>`/`<File>` JSX to be nested directly inside a consumer package's
  own JSX (e.g. `@johnhenry/servable`'s `<Router>`/`<Group>`) in the same
  file, under that package's `@jsxImportSource` pragma. Both runtimes'
  `jsx()` already called function-typed tags directly, so this always
  worked at runtime; only the type-checker rejected it, since fileable's
  own Fragment marker is a different `Symbol.for(...)` key than any
  consumer's. See `servable`'s README "Mounting without `from=`" for the
  full writeup.

## 0.0.1

### Added
- **`FILEABLE_DESCRIPTOR`**: a `Symbol.for("fileable.descriptor")`
  global-registry brand every `Dir`/`File`/`Rm`/JSX-produced descriptor now
  carries. Lets a consumer package (`servable`) recognize a fileable
  descriptor appearing as a raw JSX child, not just behind a `from=` prop,
  without shape-based duck typing -- every `Descriptor`, from any package
  built the same way, has the identical `{tag,props,children}` shape, so a
  structural check alone can't tell them apart once a fileable node might
  appear anywhere a servable node could. A global-symbol-registry key means
  a consumer needs no import of this package at all to check for it.

### Fixed
- **`<Dir from="glob">` crashed with a raw `EISDIR` instead of skipping a
  symlink that points at a directory.** `glob`'s `nodir: true` filters by
  each match's own dirent type (an `lstat`), not its followed real type --
  a symlink whose *target* is a directory survives that filter and comes
  back looking like a file match, and reading it later threw. Found by
  actually matching one (a real symlink cycle in a temp directory,
  `ln -s . loop`) through `resolve()`. Now each match is `stat`-checked
  (following the link) after globbing; a match that resolves to a
  directory, or can't be `stat`-checked at all (a broken symlink), is
  skipped with a `warn()` instead of failing the build. This is also what
  keeps a symlink cycle like `loop -> .` from being read as content --
  `glob`'s own `follow: false` default already stops `**` from recursing
  more than one level into a symlinked directory, so the only remaining
  gap was this one dirent-vs-real-type mismatch for a symlink a glob
  matches *directly*.
- **`<Dir from>`'s subdirectory-preserving naming silently collapsed to a
  bare basename whenever the glob pattern itself was absolute**, which
  could then produce a false "duplicate output path" error for two
  same-named files in different subdirectories (confirmed by reproducing
  it). The prefix-stripping check compared an absolute pattern-base against
  a match path made relative to `cwd` -- two representations that never
  actually shared a prefix. Fixed by resolving the pattern's own base to an
  absolute path up front and computing each match relative to *that*
  (the same fix already applied to the equivalent logic in the sibling
  `servable` package).

## 0.0.0

Adopted into the `@johnhenry/*` family: renamed from unscoped `fileable` to
`@johnhenry/fileable`, version restarted at 0.0.0 (a new address and era,
not a maturity signal -- see the README's provenance note). The v2 rewrite
below was never released unscoped; the scope migration and the rewrite's
first real release happen together. Default branch renamed `master` ->
`main`. Every `import ... from "fileable"` (including the string `eject`
itself generates in its output) now reads `"@johnhenry/fileable"`.

## 2.0.0

Full rewrite per the v2 design PRD. Breaking in every respect -- there is no
compatibility shim with v1.

**Why it looks the way it does:** v1's `FILE`/`FOLDER`/`CLEAR` directives are
kept as architectural idioms but reduced to three JSX primitives
(`<dir>`/`<file>`/`<rm>`), following a Docker-idioms-not-Docker-syntax
philosophy -- a small closed instruction set, `src` as an explicit
`FROM`-style inheritance point, content-hash layer caching in place of Docker
layer caching, and `as="loose" | "archive"` as a multi-stage-build-style
choice between a full/slim materialization of the same tree.

### Fixed (pre-release bug hunt)
A general correctness pass before the first real release, verified by
actually reproducing each one in a scratch directory before fixing it, not
just by reasoning about the code:
- **Incremental cache didn't check the output still existed.** `isUnchanged`
  only compared hashes -- if a previous build's file, directory, or archive
  was deleted by hand (or a previous run was interrupted partway), a rebuild
  with caching on (the default) silently reported "skip" forever and never
  recreated it. Now every "unchanged by hash" artifact is also checked
  against disk before being skipped; if it's missing, it's rewritten
  regardless of the hash. Applies to loose files, loose dirs, and archives.
- **Calling `render()` twice on the same tree object corrupted the second
  call.** Build/Resolve mutate descriptor nodes in place (folding resolved
  `src`/`cmd` content into `props.__resolvedContent`, splicing `<Dir from>`
  matches into `children`) -- reusing one tree object across two `render()`
  calls (a natural SDK pattern: build a tree once, render it under different
  options) leaked the first call's mutations into the second. Confirmed with
  a real PNG: its content literally doubled on the second call. Fixed by
  deep-cloning the tree once at the top of `render()`, before Build ever
  touches it.
- **A loose `symlink` pointing at a target inside an archive silently
  pointed at nothing.** Archive-internal artifacts' `outputPath` is relative
  to the archive's own root, not the real filesystem, but Layout was
  computing a real symlink target from it anyway. Now throws a clear error
  instead of producing a symlink to a path that doesn't exist.
- **`onConflict` was silently ignored for symlink `<File>`s.** A pre-existing
  path (real content, not something fileable wrote) got force-removed and
  replaced with a symlink regardless of `onConflict="error"`/`"skip"`. Now
  honored the same as for regular files; `"append"`/`"prepend"` (which don't
  make sense for a symlink) throw when there's actually something to
  conflict with, and behave like a normal write when there isn't.
- **A Promise used directly as JSX content silently stringified to
  `"[object Promise]"`.** The realistic trigger is an async component --
  `<AsyncFoo/>` invokes it immediately and gets back a Promise, not its
  eventual result, since Resolve only ever awaits promise-valued *props*
  (`src`, `cmd`, ...), never arbitrary child content. Now throws instead of
  silently writing garbage.

### Added
- Fileable's own JSX runtime (`fileable/jsx-runtime`, `fileable/jsx-dev-runtime`)
  -- no React/Solid/Astro dependency.
- A five-stage evaluation pipeline (Build -> Resolve -> Layout -> Hash ->
  Write), each stage independently exported and testable.
- Nameless inlining: a `<file>`/`<dir>` nested inside a `<file>` becomes a
  content fragment instead of a path, unifying "compose fragments into one
  file" and "compose files into a folder" into one rule.
- Three interchangeable render targets from the same authored tree: loose
  files/dirs, a `.zip` archive (`as="archive"`, via `fflate`), or a single
  concatenated file (via nesting a `<dir>` inside a `<file>`).
- Content-hash incremental builds via `.fileable-lock.json`; unchanged
  artifacts are skipped on rebuild (archives are treated as one atomic unit).
- `link()`, `warn()`, `glob()`, `useCollection()` runtime API.
- `symlink` support on `<file>`, with a documented degrade-to-copy fallback
  (plus a warning, or a hard error under `strict: true`) when the render
  target can't hold a real symlink, and a Windows
  EPERM/no-Developer-Mode fallback at write time.
- `cmd` attribute (shell out, use stdout as content), gated behind an
  explicit `allowExec: true` render option.
- `join="dom-merge"` for merging multiple full/partial HTML fragments into
  one shared `<head>`/`<body>` instead of a raw string concatenation.

### Removed
- The `fileable-component-file`, `fileable-component-folder`,
  `fileable-component-clear`, and `fileable-iterator` companion packages --
  everything now lives in this one package.
- The `react`/`react-dom`/Babel/Rollup/TSLint/Tape toolchain.
- The `WARNING`/`ERROR` yieldable directives (replaced by `throw` for fatal
  errors and `warn()` for non-fatal ones).
- The `renderConsole` dry-run renderer (not part of the v2 design; may return
  as a dedicated preview mode if there's demand).

### Added (post-review)
- `markdown(text)` runtime helper -- a thin, synchronous wrapper around
  `marked`. Convenience only; content transformation is otherwise just
  calling any function you like inline (`{myTransform(text)}`), no fileable
  involvement needed. `examples/02-blog-with-index` now renders post bodies
  through it instead of dumping raw markdown text into the HTML output.
- `File`/`Dir`/`Rm` exported as ordinary functions (`import { File, Dir, Rm }
  from "fileable"`) -- **and now the only supported way to reach the three
  primitives.** The bare lowercase `<dir>`/`<file>`/`<rm>` tags are reserved
  and throw a clear error pointing at the correct import if authored
  directly (`jsx-runtime.ts`'s `RESERVED_TAGS`); they briefly worked as
  interchangeable spellings before this was tightened up. Every template
  now has one real, importable, "go to definition"-able symbol per
  primitive instead of a string matched inside the JSX runtime dispatch.
  Also callable directly without JSX, e.g. `File({ name: "a.txt" })`. All
  three examples updated to `<Dir>`/`<File>`/`<Rm>`.
- `fileable build <template>` CLI (`bin/fileable.ts`, `dist/bin/fileable.js`
  via the `fileable` bin entry): imports a template module's default
  export and renders it, so templates don't each need their own `await
  render(tree, {...})` boilerplate. `outDir`/`cwd` default to the template
  file's own directory. All three examples switched from self-contained
  scripts (each calling `render()` itself) to `export default template;`,
  now driven by the CLI instead.
- `fileable build --var key[:type]=value` (repeatable, `bin/vars.ts`):
  passes typed values into a template whose default export is a function
  (`(vars) => <Dir>...`) instead of a plain tree. TypeScript-like type
  annotation (`key:type=value`) controls how the CLI-string value is
  coerced -- `string` (default), `number`, `boolean`, or `json`; `--var
  draft`/`--var draft:boolean` with no `=value` is shorthand for `true`.
  `--var` on a plain-tree template is ignored with a warning, not an error.
  `examples/01-hello-world` now takes an optional `--var name=...`.
- `<Dir from>` now preserves matched files' subdirectory structure relative
  to the glob's fixed prefix (`assets/**/*` matching `assets/en/index.html`
  produces a child named `en/index.html`, not just `index.html`) instead of
  flattening every match to a bare basename -- which, besides losing
  structure, meant two matches sharing a basename in different source
  subdirectories silently collided on write with no warning (confirmed and
  fixed after being asked about "filling" a folder from existing files).
- Two artifacts resolving to the same output path within one build now
  throw a clear `FileableError` instead of silently colliding (previously:
  both got written, whichever ran last in Write won, with no trace the
  other was ever lost). Kept as an unconditional error rather than a
  choice, since it's essentially always an authoring mistake.
- `onConflict="replace" | "append" | "error"` on `<File>` (default
  `"replace"`, matching prior behavior): governs what happens when Write
  is about to touch a path with content already on disk from *outside*
  this build (not something the current tree already produced or a
  cache-skipped-as-unchanged file). `"append"` restores the `append`
  behavior v1's `FILE` directive had and this rewrite hadn't carried
  forward; `"error"` refuses to touch it. Loose target only.

### Added (examples)
- `examples/03-docs-archive-and-single-page`: the same three `src` partials
  feed both an `as="archive"` zip of individually-addressable pages and a
  `join="dom-merge"` single page, demonstrating SS5.2 ("three
  materializations of the same authored tree") concretely.
- `examples/04-build-log`: `onConflict="append"` accumulating one
  timestamped line per `fileable build` run into `build-log.txt` instead
  of overwriting it each time; also takes an optional `--var message=...`.

### Added (`eject` -- build's other dual)
`build` turns a JSX tree into a real filesystem tree; nothing did the
reverse. Added `fileable eject <path>` (SDK: `reflect(path, options)`),
which walks a real path and generates the fileable TSX source that would
build it, so `fileable build`'s output and `eject`'s output round-trip
through each other, byte-for-byte including binary files.

The one decision `build` never has to make that `eject` does: per file, is
its content **inlined** as source text, or **referenced** via `src="..."`
pointing back at the real file? `contentMode` (default `"infer"`) sniffs
via the same UTF-8 round-trip check `content-util.ts` already built for
binary-safe `src`/`cmd` -- text inlines, binary references, for free.
`"inline"`/`"ref"` force one for every file (forcing `"inline"` on binary
content throws -- there's no safe way to put raw bytes into source text).
`content` overrides (`glob -> mode`) win over the global mode for specific
files. `"ask"` defers the decision -- to an interactive CLI prompt, or an
`onAsk` callback for SDK callers -- for *text* files only, since binary
content has exactly one valid answer and there's nothing to ask about it.

Referenced files default to **not** being copied -- `src` points at the
real file's original location, computed relative to `outFile`/`--out`
(default: a sibling `<name>.tsx` next to the ejected path, so the
reference collapses to pointing right back into the directory being
described). `copyAssets`/`--copy-assets` copies referenced files into an
`assets/` directory next to the output instead, for a template that can
be moved independently of the tree it came from.

Deliberately not captured: file mode/permission bits, and the
`useCollection`/`linkTo` authoring-time relationships that produced a tree
-- `eject` reconstructs structure and content, not how a human got there.
`.fileable-lock.json` is skipped on the way in, since it's fileable's own
bookkeeping, not a real asset -- ejecting a tree that fileable itself just
built shouldn't produce a giant inlined JSON blob as a side effect.

### Fixed (consistency audit)
A diagnostic-only pass (checked docs against actual code/CLI output
directly, not from memory) found two real issues, fixed after:
- README's CLI options block had drifted from the real `--help` output --
  `-o, --out-dir`'s description was missing the build-vs-clean distinction
  added when `clean` shipped. Resynced.
- `as`, `join`, and `onConflict` were validated with inconsistent rigor:
  `as` got a check for the *nested-archive-conflict* case, but none of
  the three rejected an outright unrecognized value (a typo like
  `onConflict="repalce"` silently behaved like `"replace"`, with no error
  -- inconsistent with this codebase's own established fail-loudly
  convention everywhere else). All three now throw a clear `FileableError`
  for an unrecognized value. Also consolidated `join`'s parsing (layout.ts
  and serialize.ts each did the same unchecked cast independently) into
  one validated `parseJoin()` helper both call.

### Added (completeness audit: duals and supplementary states)
Prompted by an explicit "find missing duals/complementary/supplementary
operations" pass. Real gaps found and closed:
- `fileable clean [dir]` -- `build`'s missing dual. Removes exactly what a
  previous build wrote, read from `.fileable-lock.json` itself (not a
  guess at what "looks generated"), then removes the lock file too.
- `--dry-run` on both `build` and `clean` -- the missing "plan" side of
  this project's own "Docker idioms, not Docker syntax" framing (SS1.1),
  which otherwise only had the `apply` side. Runs the full pipeline (through
  Hash for `build`) and reports written/skipped/removed without touching
  disk, including the lock file.
- `onConflict="skip"` -- a genuinely missing state between `"replace"`
  (clobber it) and `"error"` (fail the whole build): leave an existing
  file completely untouched and keep going, for scaffolding that shouldn't
  overwrite something a user may have already customized but also
  shouldn't abort over that one file.
- `onConflict="prepend"` -- `"append"`'s direct mirror (new content before
  what's there, instead of after).

Checked and deliberately **not** added (false-positive duals, or ruled out
by the project's own non-goals):
- A read-only counterpart to `cmd`'s arbitrary execution -- unnecessary;
  templates are already plain JS/TS modules with full access to
  `process.env` and anything else read-only, no fileable-specific
  mechanism needed (consistent with "extension via plain JS, not new
  mechanisms").
- A reverse `markdownToHtml` (HTML -> markdown) -- fileable is a
  generator, not a round-trip converter; there's no scenario where it
  reads its own prior output back as an authoring format.
- A CLI "status"/inspect command to read back a previous build's state --
  `.fileable-lock.json` is already plain, human-readable JSON; a dedicated
  command would mostly just reformat something already directly
  inspectable, unlike `clean`, which does something genuinely tedious/
  error-prone to do correctly by hand.
- A fourth structural primitive (e.g. some "read" counterpart to
  `File`/`Dir`/`Rm`'s create/create/delete) -- the PRD's three-primitive
  closed set is a deliberate constraint, not an oversight; data access is
  already meant to live in plain JS (`glob()`/`useCollection()`), not a
  new tag.

### Fixed (found during the same audit)
- `<Dir as="archive">` nested inside an already-archived subtree, or
  `<Dir as="loose">` nested inside one trying to escape back out, were
  both silently ignored (fell through to "regular nested dir," still
  inside the outer archive either way) instead of erroring. Neither
  nested archives nor un-archiving mid-tree are supported, so both now
  throw a clear `FileableError` instead of silently doing the wrong thing.
  (First attempt at this fix only caught the *mismatched*-target case,
  missing archive-in-archive with the *same* requested value -- caught by
  actually running the test, not just reading the diff.)

### Changed (naming, before first release)
- `link()` renamed to `linkTo()` and `markdown()` renamed to
  `markdownToHtml()` -- both names were ambiguous about what they actually
  do (`link()` doesn't say to *what*; `markdown()` doesn't say *to what
  format*). Neither had shipped yet, so this is a same-version rename, not
  a deprecation -- every call site in the runtime, tests, examples, and
  this README was updated together.

### Fixed (binary content, found by testing the README's own claims)
- `src` (file reads and URL fetches) and `cmd` stdout forced UTF-8 decoding
  unconditionally, silently corrupting anything that wasn't valid UTF-8
  text -- confirmed by round-tripping a real PNG through `src`: every
  non-UTF-8 byte came back as a replacement character, growing a 69-byte
  file to 83 corrupted bytes. Fixed (`content-util.ts`): read raw bytes
  always, then decide text vs. binary by UTF-8 round-trip -- text stays a
  plain `string` (identical behavior/hash for every existing text
  scenario, zero test breakage), binary becomes a `Buffer`, preserved
  byte-exact through Layout's content composition, Hash's digest (`Buffer`
  fed directly to `crypto`'s `update()`, not string-concatenated first),
  the loose writer (`fs.writeFile` already accepts a `Buffer`), and the
  archive writer (a `Buffer` *is* a `Uint8Array`, used directly instead of
  `fflate`'s `strToU8`). Verified round-trip-identical for `src`, `cmd`,
  and inside a `.zip`. The README's "Not a fit: image/binary asset
  pipelines" line was wrong as stated -- corrected.

### Fixed (found while closing test-coverage gaps, before first release)
- `src="partial.js"` reused across two separate `<file src>` occurrences
  spliced the *same* object (Node's `import()` cache memoizes module
  namespace objects) into two places in the tree, silently violating SS5.4
  ("the same JSX element instance must not appear twice") whenever that
  shared content contained a `link()`/nested `<file>`. Fixed with a
  `cloneDescriptorTree()` deep-clone (preserving internal identity
  relationships within each clone) before handing an imported module's
  default export off to Build. Found while building the archive +
  dom-merge example above, which reuses the same `src` in two places.
- `.fileable-lock.json` was keyed by `outputPath` alone, which collides
  across sibling archives that happen to share a relative path (e.g. two
  `as="archive"` dirs each containing their own `index.html`) -- now keyed
  by the artifact's fully-qualified `id`.
- An archive's aggregate hash sorted its descendants' bare hash *values*,
  not hash bound to path -- two files swapping content across paths
  produced the same aggregate hash. Fixed by hashing a canonical, path- and
  kind-tagged manifest instead.
- `mode` wasn't part of an artifact's hash at all, so a mode-only change
  would never trigger a rewrite -- and separately, `fs.writeFile`'s own
  `mode` option is a no-op on an existing file, so even a rewrite wouldn't
  have actually re-`chmod`ed it. Both fixed: `mode` now participates in the
  hash, and Write always applies `mode` via an explicit `chmod`.
- `<rm target="!negated">` was broken for any `<rm>` not at the render
  root: joining the target with its directory context buried the leading
  `!` mid-string, and separately the negated branch always globbed the
  entire `outDir` rather than scoping `**` to the `<rm>`'s own directory.
- A `symlink` given as a literal string target was run through the same
  root-relative-path conversion as a `Descriptor` target, double-relativizing
  it (`ln`-style semantics require using the string as-is).
- `link()` used inside a plain markup tag's attribute (e.g. `<a
  href={link(...)}>`, the common case) was never substituted, because
  Layout's substitution pass only tracked "current artifact" via an
  identity map populated for `dir`/`file` nodes -- markup nodes fell through
  to `undefined` and were silently skipped.

### Notes on two PRD ambiguities resolved during implementation
See the pull request description for the full reasoning; in short:
- `link()`/`symlink` targets are resolved via an opaque marker substituted
  during Layout (once the path table is complete), not synchronously at the
  JSX call site.
- `useCollection()` dependency tracking is conservative (folded into every
  artifact's hash for the current build) rather than attributed per
  consuming artifact, since `useCollection()` is typically called at module
  top level, before any artifact exists to attribute it to.
