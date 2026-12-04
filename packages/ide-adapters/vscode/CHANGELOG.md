# Changelog

All notable changes to the Babel TCC extension are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-04

### Added

- **The translation commands are now reachable without the Command Palette.** A button in the editor
  title bar opens the translated view of a supported file, and turns into "show original" once you
  are in that view; the editor context menu offers the editable view, the read-only view and the way
  back. Every one of these surfaces declares when it applies, so an action that does not fit the file
  you are on is not shown at all instead of being shown and then refused. With the editor split, each
  title bar answers for its own file: the group showing a `README.md` offers nothing, even while the
  active group holds a translated view.
- **Try it without a project: "Babel TCC: Open Example".** Pick one of six short examples — a
  "Hello, World" in C#, plus one example in each supported language — and it opens already
  translated, with no folder open and nothing to set up. The examples now ship inside the extension;
  each one is copied to the extension's own storage the first time you open it, so you can edit and
  save it freely, and your changes are still there the next time. Also on `Ctrl+Alt+U` `X`.
- **A welcome walkthrough, "Get Started with Babel TCC".** Right after installation VS Code shows four
  short steps: choose your language, open an example, edit and save it and see the original, and
  translate names with `tradu`. While translation is off, a first step turns it on, so the tour
  never leads to an untranslated example. Each step has a button that does it and marks it as done,
  so the whole tour works from the keyboard, and the example opens beside the walkthrough instead of
  covering it. Closed it? "Babel TCC: Open Introduction" brings it back.
- **Keyboard shortcuts, as a chord starting with `Ctrl+Alt+U` (`Cmd+Alt+U` on macOS):** `T` toggles
  translation, `I` picks the target language, `V` opens the translated view and `O` goes back to the
  original. The prefix is free in VS Code's default shortcuts, so installing the extension takes no
  built-in shortcut away, and it stays clear of the keys the Brazilian ABNT2 layout reaches through
  `AltGr`: on Windows `AltGr` reaches applications as `Ctrl+Alt`, so a shortcut on the wrong key
  would fire while you were simply typing a character.
- **The extension now works in Restricted Mode.** A folder you have not trusted yet (typically one
  downloaded from the internet) used to disable Babel TCC silently. It now translates there with the
  tables that ship with the extension; a translations path set in that folder's settings, or a
  translations folder next to it, is only used once you trust the folder, because saving the
  translated view applies those tables to your original file.
- **Screen readers now announce the status bar item properly.** It used to be read as just "PT-BR";
  it now says it is Babel TCC, whether translation is on, which language is active and that
  activating it opens the language picker. The item is also named "Babel TCC" in the status bar's
  own menu, where it can be hidden or shown.

### Changed

- **The target language is now picked from a list, not typed by hand.** Settings shows a dropdown
  with every language written in its own script — `Português (Brasil)`, `Deutsch`, `日本語 (romaji)`,
  `العربية` — instead of an empty text box that expected you to already know the code was spelled
  `ja-jp-romaji`. The same list is offered for the per-language overrides, and the five Babel TCC
  settings now appear in order of how often they are used rather than alphabetically.
- Command titles no longer repeat `Babel TCC: `. The prefix now comes from the command category, so
  VS Code still shows "Babel TCC: Open Translated View" in the Command Palette while the context menu
  shows just "Open Translated View", where the prefix was only noise. All 7 interface locales were
  updated.

### Fixed

- **"Show Original Code" no longer bounces back to the translated view on Windows.** Windows does not
  guarantee the case of the drive letter, so the same file could reach the extension as `C:\...` in
  one place and `c:\...` in another within the same session. The extension compared those as two
  different files: the original you asked for was replaced again by the translated view, and the
  same mismatch could keep a language switch from reloading an open view, or let two saves of the
  same file run at once. Paths are now compared ignoring only the drive letter case; on Linux and
  macOS, where paths are genuinely case sensitive, nothing changes.
- **No more error in VS Code's own log when the extension shuts down.** The translation engine ends
  a moment after VS Code has closed the extension's Output channel, and the extension still tried
  to log that, leaving `Error: Channel has been closed` in the extension host log on every reload
  or exit. Nothing visible broke, but it was an unhandled error; events of the engine that arrive
  after shutdown are now dropped instead.
- **A broken translation engine is no longer restarted forever.** The limit of 3 crashes never
  triggered, because every restart reset the count: an engine that crashed on start (a damaged
  installation, for example) was restarted on every request, with no message. Now 3 crashes in a
  row, with no valid answer from the engine in between, stop the restarts and show the warning once, with
  a button that opens the log; later requests fail quietly instead of repeating it.

## [1.1.0] - 2026-08-16

### Added

- **JavaScript support** (`.js`). The 38 reserved words of JavaScript are now translated to your
  natural language in all 10 supported locales, using the fast Text Scan path — no external parser
  or extra runtime is required. Strings, comments and template literals (including `${...}`
  interpolation) are left untouched, and saving the translated view restores the original English
  keywords on disk.

### Notes

- JavaScript translation is keyword-only: `// tradu[lang]:` identifier annotations remain exclusive
  to C# and Python, which have a full parser available. This is the same scope already documented
  for VisuAlg and Portugol Studio.
- The contextual keywords `of`, `as`, `from`, `get` and `set` are deliberately excluded. They are
  commonly used as identifiers and property names, and a text scan cannot tell the two apart —
  including them would produce incorrect translations.

## [1.0.0] - 2026-05-28

First stable release.

### Fixed

- Switching the target language now reliably re-translates every open file **in place**: the content
  updates in the same tab, focus stays on the file you were on, and no duplicate or stale tab is left
  behind. Previously a language switch could fail to re-translate, move focus to another file, or
  leave the old translated tab open.

## [0.9.3] - 2026-05-27

### Added

- Per-platform self-contained packages (Windows, Linux and macOS, x64 and arm64) that bundle the
  .NET runtime — **no .NET installation required**. A universal package (requires the .NET 8
  Runtime) remains as a fallback for any platform without a dedicated build.
- UI localization in French, German, Italian and Japanese (in addition to the existing languages).
- C# property accessor keywords `get` and `set` are now translated (only in accessor context, so
  identifiers named `get`/`set` are left untouched).
- Demo GIF and per-language screenshots on the README / Marketplace page.

### Fixed

- `// tradu[lang]:` identifier annotations now work for language codes with more than two segments,
  such as `ja-jp-romaji` and `pt-br-ascii` (previously these were silently ignored).
- Syntax highlighting of translated keywords and identifiers now works for non-Latin scripts
  (Chinese, Arabic) and for words starting with an accented letter.

## [0.9.2] - 2026-05-27

### Fixed

- .NET detection on activation now checks for the .NET 8 **Runtime** instead of the
  SDK. The previous check used `dotnet --version` (which reports the SDK) and falsely
  warned that the SDK was required on runtime-only machines — the extension only needs
  the runtime.

### Changed

- Release pipeline hardened: publishing to the Marketplace and Open VSX now retries on
  transient failures and is idempotent (skips when the version is already published),
  so a transient timeout no longer blocks the release or requires a manual rerun.

### Added

- README translations in English and Spanish in the repository.

## [0.9.1] - 2026-05-26

### Fixed

- README was missing from the published Visual Studio Code Marketplace
  listing, leaving the overview page blank. The release pipeline now copies
  the README into the extension before packaging.

### Added

- Automatic publishing to the Open VSX Registry, so the extension is
  installable from VS Code Marketplace and Open VSX-based clients alike.
- Localized extension manifest (English, Brazilian Portuguese, Spanish):
  command titles and setting descriptions now follow the editor's display
  language.

## [0.9.0] - 2026-05-25

First public release on the Visual Studio Code Marketplace.

### Added

- Real-time translation of source code keywords and identifiers to a target
  natural language.
- Support for C# and Python source files.
- Support for the VisuAlg (`.alg`) and Portugol Studio (`.por`) dialects.
- Translated views: editable and read-only.
- Per-language target overrides via `babel-tcc.languageOverrides`.
- Configurable translations path (`babel-tcc.translationsPath`) with
  auto-detection of a sibling translations repository and embedded fallback.
- Commands: toggle translation, select language, open translated view
  (editable/read-only), and show original code.
