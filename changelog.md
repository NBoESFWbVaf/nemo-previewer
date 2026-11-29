# Changelog

All notable changes to the Nemo Previewer are documented in this file. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning: [Semantic Versioning](https://semver.org/).

## \[Unreleased\]

### Removed

- Repo cleanup (user decision): the flat module copies in the repository root are gone – the seven `previewer_*.py` modules, `REFERENCE.md` and `po/de.po` live only in the subfolder `nemo-previewer-modules/`, as in the 1.0.0 release tree. The root keeps the entry point `previewer.py`, the docs and the pot file. The INSTALL copy steps now source the modules and the translation catalog from the subfolder (they had referenced root paths that the 1.0.0 tree no longer had). No code change, no version bump – the deployment layout is untouched.
- Repo cleanup (user decision, follow-up): the two unused duplicate copies `previewer_render_select.py` and `previewer_render_util.py` in `nemo-previewer-modules/` are gone. They were byte-identical leftovers of the module-split era, imported by nothing (the code imports `previewer_select` and `previewer_util`); both were verified byte-identical to the current 1.19.3 modules immediately before deletion, so nothing newer was lost. The real modules are untouched. No code change, no version bump – the deployment layout is untouched.

## \[1.24.1\] – 2026-11-29

### Fixed

- B36 (deploy feedback): the header arrows were not displayed reliably – after setting a maximum width (or any state flip) the button(s) went EMPTY. Cause: `_update_maxw_button` replaced the button image with a freshly created `Gtk.Image` on every update; a new child widget inside an already-shown button stays hidden (visibility flag false) until it is shown explicitly. Fix: the button now owns ONE persistent `Gtk.Image`; the update only swaps the icon via `set_from_icon_name` – no widget replacement, no hidden children.

### Added

- F97 (user wish): the right-hand reset arrow is back. It sticks to the RIGHT end of the header and returns the preview column to the configured width with one click (former F63 button, unchanged icon chain and tooltip). The stateful arrow at the left end keeps its behaviour: collapsed it points LEFT and snaps to the maximum width, expanded it points RIGHT and returns the column to the configured size. No new msgids (225/225).

## \[1.24.0\] – 2026-11-29

### Changed

- F96 (user wish): the two arrow buttons in the panel header are merged into ONE stateful button at the left end. Collapsed (the preview column is at or below its configured width) the arrow points LEFT and a click snaps the column to the configured maximum width (0 = no maximum, then no-op) – the former F95 behaviour. Expanded (the column is wider than configured) the arrow points RIGHT and a click resets the column to the configured width – the former F63 behaviour. The separate reset-width button at the right end of the header is removed. Icon and tooltip follow the live state (updated on every allocation, after clicks and from the width settings handlers). No new msgids (225/225) – both tooltips already existed.

## \[1.23.0\] – 2026-11-29

### Added

- F94 (user wish): the maximum width of the preview column is configurable. New spin "Maximum preview width (px)" in Settings → General (0-8000 px, step 10, default 0 = no limit, config key `preview_max_width`); the divider cannot drag the column past the maximum – the clamp runs on every allocation of the preview (drags, window resizes, first show) and also fires immediately when the value changes in the settings. An open secondary column keeps its width (F66 rule).
- F95 (user wish): a left-arrow button at the LEFT end of the panel header (go-previous-symbolic) snaps the preview column to the configured maximum width with one click; without a maximum (0) it stays a deliberate no-op.

Three new msgids (225/225).

## \[1.22.0\] – 2026-11-29

### Added

- F93 (user wish): two run buttons for executable files in the bottom toolbar. While the previewed file is executable (ELF or shebang script with an execute bit, single selection), the toolbar shows "Run in a terminal window (stays open after exit)" and "Run the program"; a file that is not executable keeps them hidden, and the F74 file monitor flips them live the moment the executable bit changes – the buttons appear as soon as the file is made executable and disappear when the bit is removed. The terminal button starts the program through the first terminal emulator found (x-terminal-emulator, gnome-terminal, mate-terminal, xfce4-terminal, konsole, xterm, tilix, via shutil.which) inside a bash that changes into the file's folder; a trailing "read" keeps the window open after the program exits (the window never closes by itself) and the exit status is echoed. The run button starts the program directly (bash cd+exec, detached, no terminal). Both use the file's folder as working directory.

### Changed

- The "Open with the default application" button moved from the panel header into the bottom toolbar – leftmost position, same icon, tooltip and behavior.

Two new msgids (222/222).

## \[1.21.1\] – 2026-11-29

### Fixed

- B34 (user feedback on 1.21.0): the Auto mode of the document dark-mode fallback read the theme backwards and unreliably – it compared the luminance of the theme TEXT color (< 0.5 means dark), but in a dark theme the text is light, so Auto inverted in light themes and did nothing in dark ones. The Auto decision now uses three robust signals in order: the `gtk-application-prefer-dark-theme` setting, a theme name containing "dark" (case-insensitive, e.g. Mint-Y-Dark), and only as a last resort the luminance of the widget's resolved BACKGROUND color (< 0.5). Always/Never stay explicit.
- B35 (user wish): inverted document pages glared with absolute black – a white page inverted to rgb(0,0,0). The inversion now lifts the result by painting 12 % white over the inverted surface (cairo OVER), so pure black becomes a dark gray (~31/255) and the page matches the dark theme instead of piercing it. Bright content stays bright; no config change.

## \[1.21.0\] – 2026-11-29

### Added

- F92 (user wish): a dark-mode fallback for PDF and Office documents. New setting "Dark mode for documents" in Settings → Documents with the modes Auto (dark theme), Always and Never – default Auto, persisted as config key `doc_invert`. In auto mode the theme text luminance decides; light pages are inverted at cairo speed with a single white DIFFERENCE paint over the rendered page, office thumbnails take the same path. A smart skip keeps already dark pages untouched (mean luminance below 90/255), so dark slides, covers and scans stay as designed. Printing is never inverted (it renders via `render_for_printing`). Five new msgids (220/220).

## \[1.20.0\] – 2026-11-29

### Added

- F91 (user wish): the labels of the settings sections are bold now. A new helper `_settings_frame` builds every settings frame: it wraps the translated section title in bold markup (escaped via GLib.markup_escape_text) and is used by all five sections (General, Text files, Documents, Fonts, Archive).

### Fixed

- B33 (deploy finding, 1.19.4): in the secondary column the "Fonts" and "Archive" fieldsets were indented against the other sections and their content had no padding. Both frames carried the 8 px border width on the frame itself instead of on the inner box – the padding now sits on the inner box like in the other sections, so all sections align flush and their content keeps the same distance to the frame edge.

## \[1.19.4\] – 2026-11-13

### Added

- F90 (user wish): the width of the secondary column (the one that opens for the settings and the more views) is now configurable in the settings. New spin button "Secondary column width (px)" in Settings → General next to the panel start width, range 320–2000 px, default 520 px (the 1.3.1 value); the value is persisted in the config (`aux_width`) and applies when the column next opens. Manual divider drags still win for the current session (1.2.1 rule unchanged) – the setting defines the default, not a lock. Two new msgids (215/215).

## \[1.19.3\] – 2026-11-13

### Fixed

- B32 (deploy finding, running-operation test): when a Markdown file (or another WebKit-rendered document) was opened, the preview painted a WHITE background until the document had finished rendering – in dark themes this flashed hard and hurt the eyes, even as a brief flicker on fast loads. Root cause: a WebKit2 webview paints its default background color (white) for every paint before the first content arrives; only the loaded document's body CSS then switched the preview to the theme colors. Fix: the Markdown preview webview now gets `set_background_color()` with the theme background color immediately after creation, before `load_html()` runs – the very first paint is already theme-correct. The EML HTML preview deliberately keeps its white ground (F86 decision: mails are designed for a light background), and the two print webviews are offscreen. No new msgids (213/213).

## \[1.19.2\] – 2026-11-13

### Fixed

- B30 (deploy finding, 1.19.1 round): in Markdown files whose lines are separated by single line breaks without a blank line between them, the WebKit HTML preview collapsed every paragraph into one continuous block of text – the line endings disappeared. Root cause: the markdown-it HTML engine runs with CommonMark/GFM defaults, where a single newline inside a paragraph is a soft break that renders as a space – but the Pango text preview (and the legacy parser) render every line separately, and Obsidian, whose dialect the preview follows, renders soft breaks as line breaks, so the paths disagreed and files written without blank lines turned into an unreadable mass. Fix: the HTML engine is now built with `breaks: true` (both the gfm-like and the commonmark branch) – soft breaks render as `<br>` in the preview and in the print, matching the Pango paths and Obsidian; the Pango paths are unchanged (they already kept the line endings). The mathjax selftest fixture gains a two-line paragraph and asserts the `<br>` on both pipelines – the suite stays at 8 fixtures. No new msgids.

## \[1.19.1\] – 2026-11-12

### Fixed

- F89 follow-up (deploy finding, 1.19.0): block math (`$$...$$` on its own lines) stayed raw text in the preview while inline math rendered. Root cause: the Pandoc superscript/subscript rules in the HTML post-processing (`^...^` → `<sup>`, `~...~` → `<sub>`) reached into the md-math containers - a formula with two carets on one line (the stripped block content is a single line) was split by a `<sup>` tag, and MathJax, which collects text per element and scans each string separately, no longer found the closing `$$` delimiter in the first fragment, so the display formula was never typeset. Inline formulas with a single caret (like `$E = mc^2$`) were unaffected - exactly the reported split. Fix: the code-split of `_md_html_extras` now also protects the `<span class="md-math">`/`<div class="md-math">` containers, so none of the Obsidian/Pandoc rules (sup, sub, mark, `%%` comments, wikilinks, embeds) can ever touch TeX content; the off pipeline is unchanged (code elements were already protected). The MathJax selftest fixture now uses a two-caret block formula and asserts both containers survive byte-identical with no `<sup>` - the shipped 1.19.0 suite would have caught this, but was not run in the deploy round. No new msgids.

## \[1.19.0\] – 2026-11-12

### Added

- F89 (user wish after the 1.18.0 deploy: "Jetzt wäre es schön, wenn wir Formeln ebenfalls gerendert bekommen würden. Im Moment sind sie nur im Klartext"): TeX formulas render in the Markdown preview AND print, via MathJax 3 as the second opt-in beside Mermaid (user decisions: MathJax 3 single-file build instead of KaTeX, print follows the F88 pattern). The engine ships as vendor files (`nemo-previewer-modules/vendor/mathjax-config.js`, authored by the extension, and `mathjax-tex-svg.js`, MathJax 3.2.2 es5 build, Apache 2.0 license in `vendor/mathjax.LICENSE`, ~2.1 MB); a new settings checkbox "Render formulas (MathJax)" (default OFF, config key `mathjax_render`) enables it. The dollarmath render rules become env-aware: with the flag the formulas keep their delimiters in `<span class="md-math">$...$</span>` / `<div class="md-math">$$...$$</div>` containers (HTML-escaped source - the browser decodes the entities when MathJax reads the text), without it they stay ordinary code elements, so the off pipeline is unchanged. The config file carries the delimiters and sets `data-mathjax-done` on `<html>` when the initial typeset finishes (pageReady override) - inline scripts are CSP-blocked, which is exactly why the configuration ships as its own whitelisted vendor file that loads BEFORE the engine. The scheme handler whitelist grows from exactly one to exactly three file names (mermaid.min.js, mathjax-config.js, mathjax-tex-svg.js), still with the 8 MB read cap - it can never become a local file reader. The preview webview enables JavaScript when EITHER opt-in is on; the print counts the md-math containers and runs the same bounded poll as Mermaid (mjx-container count, 150 ms steps, ~4 s cap, timeout prints the TeX source - never a hang), a document with both chains the polls, the EML print resets both counts. Display math gets `break-inside:avoid` so a formula never splits across pages. The stale Mermaid tooltip ("applies to the preview, not to the print" - true only until 1.18.0) is corrected. Two new msgids (checkbox label + tooltip); pot/de.po 213/213.

## \[1.18.0\] – 2026-11-12

### Added

- F88 (user report after the 1.17.1 deploy: "Nur im Ausdruck als PDF wird wieder der Code für mermaid.js im Klartext gedruckt"): the Markdown PRINT now renders mermaid diagrams too, following the same opt-in setting as the preview. The print document is built with mermaid=True (fences become `<div class="mermaid">`, the vendor script and the strict CSP are armed, `.mermaid` gets break-inside:avoid so a diagram never splits across pages); the offscreen print webview enables JavaScript ONLY when the document contains mermaid divs, and after the load finishes a bounded poll (150 ms steps, ~4 s cap) asks the page whether every div carries its SVG yet – the print dialog opens on the first "all rendered" answer or on timeout, whichever comes first (a missing vendor file or a syntax error inside a diagram degrades to printing the source text, never a hang). The EML print resets the mermaid count (EML documents never contain mermaid divs), so a stale value from a previous Markdown print cannot delay its dialog. No new msgids.

## \[1.17.1\] – 2026-11-12

### Fixed

- F87 follow-up (deploy finding, 1.17.0): the Mermaid script never loaded – every request died on `text/_mermaid_serve: suppressed: unknown asset: ` with an EMPTY name. WebKit parses `previewer-res://mermaid.min.js` with the file name as the HOST (netloc), so `request.get_path()` returned an empty string. The scheme handler now parses the URI tail itself (split on `://`, strip the leading slash, cut at `?`/`#`) and accepts both the host form and the path form – the whitelist stays exactly ONE file name from the vendor directory (8 MB read cap), the security posture is unchanged. With `mermaid.min.js` in the repo (user upload, 3.3 MB) diagrams now render with the opt-in enabled.

## \[1.17.0\] – 2026-11-12

### Added

- F87 (user wish: "der Benutzer über die Einstellungen, die Druckränder selbst einstellen"; page numbers in the footer were examined and DROPPED by user decision): the print margins of the TEXT print paths are configurable. The shared preset `_print_page_setup_a4()` (B23) takes the margin from the new setting `print_margin_mm` – ONE value in mm for all four sides (3–50 mm, default 15, clamped on load and use). The Markdown/EML WebKit print (`_md_print_loaded`) and the Pango text print (`_print_text_document`) both pass the configured value; the dbg lines print the actual margin. The office/PDF print is UNTOUCHED – it keeps the document's own page setup 1:1 (B23 decision). Page numbers ("Seite X von Y") were examined: the WebKit print paths have no per-page draw hook (only page-setup/print-settings; CSS @page margin boxes with counter(page) are not supported by WebKit2GTK), a footer would need a PDF-stamp detour – per user decision the feature is not built.
- F87 (user wish: "Inwiefern ist es möglich, mermaid.js einzubinden?"): Mermaid diagrams in the Markdown preview, strictly opt-in. The engine ships as a vendor file (`nemo-previewer-modules/vendor/mermaid.min.js`, mermaid-js 10.9.3 UMD build, MIT license in `vendor/mermaid.LICENSE`); a new settings checkbox "Render Mermaid diagrams (JavaScript)" (default OFF, config key `mermaid_render`) enables it. When enabled, the Markdown webview turns JavaScript on, ```mermaid fences become `<div class="mermaid">` blocks (new `_md_mermaid_body`, applied before the Pygments pass – the known "no lexer for alias 'mermaid'" suppression no longer fires for those blocks) and the vendored script auto-renders them on load. The script is served through the PRIVATE `previewer-res:` URI scheme (registered once per process on the default web context); the scheme handler serves exactly ONE whitelisted file from the vendor directory (8 MB read cap) – it can never become a local file reader. The generated document carries a strict CSP (`default-src 'none'; script-src previewer-res:; style-src 'unsafe-inline'; img-src file: data:; font-src data:`) – subresource loads bypass the navigation policy (B27 lesson), so the CSP is the real gate; remote images are blocked in mermaid mode (consistent with F84). Without the opt-in (or without the vendor file) nothing changes: JavaScript stays off, fences stay code blocks. The print paths keep JavaScript off – a printed mermaid fence stays a code block. Four new msgids (checkbox label + tooltip, margin label + tooltip), pot and de.po extended (207 → 211).
- Selftest suite extended (panel `--selftest`, now 7 fixtures): "mermaid" renders a fence with the opt-in off and on and pins the div conversion, the `previewer-res://mermaid.min.js` script tag and the CSP meta (off: none of them, on: all of them); it skips gracefully when markdown-it-py is missing.
- INSTALL: the copy steps and the layout description cover the new `vendor/` directory.

## \[1.16.3\] – 2026-11-12

### Fixed

- B29 (selftest, first real run by the user – German locale): the `epub` and `mobi` selftests compared against HARDCODED English labels (`"Book title"`, `"Author"`), but `_epub_data`/`_mobi_data` build their rows through `_()` – under a German locale the keys are `Buchtitel`/`Autor`, so both tests failed although the parsers extracted the metadata correctly (the FAIL detail showed the correct rows). The tests now look up the translated labels via `_()` themselves and pass in every locale. The locale dependency had been invisible since 0.61.0 because the suite had never been run on a non-English system before.

## \[1.16.2\] – 2026-11-12

### Fixed

- B28 (deploy finding, 1.16.0 follow-up): the extension did not load at all – `previewer_panel.py` imports `_eml_html_body` as a module-level function (the selftest calls it that way), but in `previewer_render_text.py` it was defined as a `TextRendererMixin` METHOD (it never used `self`). The import failed at Nemo start (`ImportError: cannot import name '_eml_html_body'`) and every preview was dead. The function now lives at module level next to the other `_eml_` helpers; the class method is gone and both call sites (`_render_eml`, `_eml_print_html`) call it directly. Process lesson: byte-exact verification cannot catch import/semantic breaks – a static import-consistency check (every module-level import name must exist as a module-level def/class/assignment in the target module) ran over all eight modules and now belongs to every round.

## \[1.16.1\] – 2026-11-11

### Fixed

- B25 (security/memory audit): WOFF1 decompression bomb – `_woff1_to_sfnt` called `zlib.decompress` WITHOUT a size limit, so a crafted WOFF1 (a few KB of stream declaring a multi-GB `olen`) allocated the ENTIRE inflated size before the length check ran. The inflate is now bounded (`decompressobj().decompress(data, expected+1)`, new helper `_zlib_decompress_capped`) and hard-capped at 64 MB per table (`_WOFF_TABLE_CAP` – real fonts, CJK included, stay below); anything not matching `olen` exactly still raises "WOFF table broken".
- B26 (security/memory audit): font files were read UNBOUNDED (`fh.read()`) in `_font_faces` – a multi-GB file renamed to .ttf would have been allocated in one piece. The read is now capped at 64 MB (`_FONT_READ_CAP`); larger files raise "font file too large (cap 64 MB)" and land in the existing hint placeholder. No new msgid.
- B27 (security audit, F86 follow-up): the 1.16.0 mail-HTML sanitizer blocked navigation and the common attributes, but SUBRESOURCE loads do not go through the policy handler – six gaps closed: (1) `data` was missing as an attribute (`<object data>`), (2) `srcset` with SEVERAL candidates ("ok.png 1x, https://evil 2x") survived when the first was local, (3) `@import` without url() ("@import \"https://…\""), (4) protocol-relative targets `url(//host)`, (5) `file:`/`ftp:` schemes in attributes – mail HTML could reference local files, (6) iframe/object/embed as ELEMENTS: a data:text/html iframe could have loaded remote subresources AFTER sanitizing, and a data:text/css URI could hide an @import as base64. The sanitizer now removes iframe/object/embed entirely, extends the attribute list (`xlink:href`, `data`), blocks file:/ftp: and data: except data:image/ (embedded images stay legitimate), empties srcset as a WHOLE when one blocked scheme appears anywhere in it, blocks protocol-relative and data:text/ targets in url(), and strips @import statements completely. CID resolution runs BEFORE the scheme pass (data:image/ survives).
- Selftest suite extended (panel `--selftest`, now 6 fixtures): "eml-html" builds a hostile mail with every vector above plus one cid: image that must SURVIVE as a data: URI; "woff-bomb" builds a WOFF1 whose table declares 96 MB and really inflates to 96 MB of zeros – the bounded inflate must reject it at the cap without inflating that far.

## \[1.16.0\] – 2026-11-11

### Added

- F86 (user report: EML files that contain HTML still rendered as plain text): mails with an HTML body now render in the preview AND print as rendered HTML, through the same WebKit pipeline as Markdown. Mail HTML is treated as untrusted content: every remote reference is neutralized before the markup reaches WebKit (`<script>`, meta refresh and `<base>` removed, all `http(s)` references in `src`/`href`/`background`/`poster`/`srcset`/`action`/`formaction` emptied, remote CSS `url()` targets blanked) – no network request can even start, tracking pixels render as empty space, links stay dead (consistent with F84). Inline images (`cid:`) resolve against the mail's own MIME parts and ride as `data:` URIs (24 MB total cap), unknown inline parts become a transparent placeholder. The preview webview runs JavaScript/plugins off and its own policy handler that only lets the programmatic load and same-document anchors through. Printing reuses the F85 WebKit print machinery with the A4/15 mm preset (B19/B23/B24); plain mails, a missing WebKit or any error keep the Pango text print as the fallback.

## \[1.15.5\] – 2026-11-11

### Fixed

- B24 (deploy feedback, follow-up to B23): the new document page setup was silently SUPPRESSED – the log showed `docs/_print_pdf: page setup suppressed: object of type 'GtkPrintOperation' does not have property 'page-setup'`, so office/PDF prints kept the wide default margins. `Gtk.PrintOperation` has NO `page-setup` property – that is the property name of the WebKit2 print operation; the documented GTK3 API is `set_default_page_setup()`. Both affected paths (office/PDF print in `previewer_render_docs.py`, EML/Markdown-Pango print in `previewer_render_text.py`) now use it; the `print-settings` property is valid on `Gtk.PrintOperation` and stays.

## \[1.15.4\] – 2026-11-11

### Fixed

- B23 (deploy feedback, office/PDF print): printing an office document (or a PDF) to PDF produced visibly WIDER margins than the document itself. The print path scaled the Poppler page into the printable area of the DEFAULT page setup (paper minus the platform default margins), so the document shrank and the white border grew. The print operation now receives an explicit `Gtk.PageSetup` built from the document: paper size and orientation from the first Poppler page, margins 0 – the document already carries its own margins. The page therefore prints 1:1 with exactly the document's margins; the uniform scale stays as a fallback for mixed page sizes. EML (and the Markdown Pango fallback) now print with the same A4/15 mm preset as the WebKit path (shared `_print_page_setup_a4()` helper) instead of the platform default margins.

## \[1.15.3\] – 2026-11-11

### Fixed

- B21 (deploy feedback, regression from 1.15.2): the Markdown HTML preview AND the WebKit print were dead – every file fell back (`HTML preview failed (not enough arguments for format string)`), the print dropped through to the Pango path and showed raw markdown again. Cause: 1.15.2's new `img{max-width:100%; height: auto;}` rule put a RAW `%` into `_MD_HTML_CSS`, which is assembled through `%`-string formatting (border/codebg/mark/link). CPython fetches the next format argument BEFORE validating the conversion character, and the argument pointer is only reset by `%(key)s` conversions – so the stray `%;` after the last mapping lookup raised exactly that TypeError. The rule now escapes the percent sign (`max-width:100%%`, which renders as a literal `100%` after formatting). The print `extra_css` is NOT `%`-formatted (it is concatenated after the mapping step), so its raw `100%` stays untouched.

## \[1.15.2\] – 2026-11-11

### Fixed

- B19 (deploy feedback, Markdown print): the print still came out in whatever paper format the print dialog started with, and text ran past the sheet edge with letters clipped at the border. The `Gtk.PageSetup` preset now carries an EXPLICIT paper size – A4 portrait (a bare `Gtk.PageSetup` inherits the platform/printer default, and the dialog's page setup REPLACES the preset completely, so anything left unset is decided by the system) – plus the 15 mm margins from 1.15.1. Two dbg lines make the geometry visible: the preset right after setting it (`page setup A4, 210 x 297 mm, margins 15 mm`) and the setup the dialog actually chose when printing starts (`printing A4, 210 x 297 mm`). The dialog response is now compared against the enum instead of a truthiness check – `WEBKIT_PRINT_OPERATION_RESPONSE_PRINT` has the value 0, so `bool()` read a confirmed print as cancelled and dropped the view/operation references right after OK instead of keeping them until `finished`.
- B20 (deploy feedback, Markdown print + preview): content wider than the printable area was simply CLIPPED at the sheet edge – images rendered at their intrinsic pixel size, long words/inline code and wide tables overflowed. The preview CSS now caps `img` at `max-width: 100%; height: auto;` and lets inline `code` wrap (`overflow-wrap: anywhere`) – oversized images shrink instead of forcing a horizontal scrollbar; the print document additionally caps `table` at `max-width: 100%` and lets paragraphs, list items, table cells and definition terms wrap (`overflow-wrap: anywhere`), so nothing grows past the paper edge.

## \[1.15.1\] – 2026-11-11

### Fixed

- B17 (deploy feedback, Markdown print): the print used WebKit's default SERIF font and wrong margins with no usable page breaks. The print document now carries the GTK theme font family (read from `gtk-font-name`, sans-serif fallback — the same family the preview uses since B17), the `@page` margin rule is GONE (it stacked on top of the print dialog's own margins — the cause of the wrong spacing); sane default margins of 15 mm on all sides come from a `Gtk.PageSetup` on the print operation (changeable in the dialog), and CSS break rules keep headings with their text (`break-after: avoid`) and stop paragraphs, list items, code blocks, tables, blockquotes, images and callouts from being cut mid-block (`break-inside: avoid`, `orphans`/`widows` on paragraphs).
- B18 (deploy feedback, WebKit HTML preview): rendered code blocks did not wrap — long lines produced a horizontal scrollbar in the preview. `pre` now uses `white-space: pre-wrap; overflow-wrap: anywhere;`, so code wraps within the pane instead of scrolling.

## \[1.15.0\] – 2026-11-11

### Added

- F85 (user report with a sample PDF): Markdown prints beautifully again — the print runs through the SAME WebKit HTML pipeline as the preview. Since the markdown-it switch (1.12.0) the print path rendered Pango markup only, and when its validation failed it fell back to raw markdown text (the sample PDF shows literal `#` headings and the mid-sentence page break of the Pango clip pagination). Now a print-styled document (white paper, black text, light code colors, `@page` margins, the configured preview font size when absolute, otherwise 13 px) loads into an offscreen WebKit view; once loaded, the WebKit print operation opens the GTK print dialog and paginates the rendered HTML itself — the print looks like the preview. The view and operation stay referenced until the print job finishes. With `markdown_engine = legacy`, without WebKit, or on any error the Pango print path stays as the fallback.

## \[1.14.0\] – 2026-11-11

### Changed

- F84 (security, user request): Links that lead outside the preview are now DEAD links — globally for all file types. In the WebKit HTML preview (F83) the navigation policy allows ONLY the preview's own document: the programmatic `load_html` load and same-document anchor jumps proceed, EVERY other navigation is ignored — link clicks included, user gesture or not (e.g. a `meta refresh` in raw HTML). The external-opening path (`show_uri_on_window`/`xdg-open` via `_open_uri_externally`) is removed entirely; blocked navigations are logged (`blocked:` line). Links stay recognizable — theme link styling in the HTML preview, the Pango fallback keeps showing the URL as small grey text — but have no function. No other renderer ever opened links (PDF, EML and e-books render them as plain text), so the extension now has no path out of the preview at all.

## \[1.13.2\] – 2026-11-11

### Fixed

- B16 (deploy feedback, WebKit HTML preview): WebKit fires a navigation policy decision for the programmatic `load_html` load itself (base URI = the file's folder). B15's handler ignored EVERY decision — that cancelled the preview's own load (blank preview) and handed the folder URI to the desktop opener, which opened a new Nemo window. The handler now distinguishes: only REAL link clicks (`is_user_gesture()`) are ignored and opened externally; the programmatic load and same-document anchor jumps (URI = base URI + `#fragment`) proceed via `decision.use()`.

## \[1.13.1\] – 2026-11-11

### Fixed

- B15 (deploy feedback, WebKit HTML preview): the settings and the navigation policy used GIR method names that do not exist on all WebKit builds — `set_javascript_enabled` is now the `enable-javascript` property (plugins likewise, in its own guard), so JavaScript and plugins are really disabled. The link URI is read from the navigation action's REQUEST (`get_request().get_uri()`); `decision.ignore()` runs unconditionally, so a failed URI extraction can never let the preview navigate away. VirtualBox guests hit a known WebKit2GTK rendering bug (the page paints once, scrolling never repaints): the preview now sets `WEBKIT_DISABLE_DMABUF_RENDERER=1` and `WEBKIT_DISABLE_COMPOSITING_MODE=1` via `setdefault` — a user-set value wins.

## \[1.13.0\] – 2026-11-11

### Added

- F83: The Markdown preview renders as a real HTML document in a WebKit2 view (`gir1.2-webkit2-4.1`, optional): markdown-it-py produces the HTML (raw HTML like `kbd`/`br`/`details` passes through, task-list checkboxes, footnotes and definition lists as real structures), the Obsidian dialect (wikilinks, embeds, `==highlight==`, `%%comments%%`) and Pandoc sub/superscript land on the rendered markup, fenced code blocks get Pygments colors when `python3-pygments` is installed, and the CSS follows the GTK theme (background, foreground and the configured preview font size). Local images and `![[embeds]]` resolve relative to the Markdown file's folder. Links open in the default browser — the preview itself never navigates, JavaScript and plugins stay disabled. Without WebKit, with `markdown_engine = legacy` or on any rendering error the Pango text preview from F67 stays (graceful degradation); the print path keeps the Pango rendering.

## \[1.12.1\] – 2026-11-11

### Fixed

- Markdown adapter gaps found with a comprehensive test document (F67 field test): subscript and superscript (`H~2~O`, `X^2^`) now render as smaller raised/sunken text; definitions lists (term + `: description`) render through the deflist plugin (isolated import – a missing plugin cannot kill the engine) with the term bold and the description indented; `<kbd>Strg</kbd>` renders as keys in code style and `<br>` as line break; `<details>/<summary>` HTML blocks show their summary line bold instead of raw tags; a wikilink without label (`[[Index]]`) no longer prints its target twice; footnote definitions carry their `[n]` label and the backref arrow is dropped.

## \[1.12.0\] – 2026-11-11

### Added

- The Markdown preview now renders through markdown-it-py (F67, own branch `feature/markdown-it`): a token adapter translates the CommonMark-conform engine output into the same Pango look as before – headings, lists, quotes, code, tables (the ASCII table renderer stays), task checkboxes, footnotes, math as code, link targets in small grey. On top of CommonMark/GFM it covers Obsidian dialect features: footnotes, `$…$`/`$$…$$` math, callouts (`[!note] …`), wikilinks (`[[target|label]]`) and embeds, `==highlight==` and `%%comments%%`; link auto-detection via linkify-it-py when installed. The packages (`python3-markdown-it`, `python3-mdit-py-plugins`, `python3-linkify-it`) are optional – without them, on the new `markdown_engine = legacy` config switch, or on any render error the built-in line parser takes over (graceful degradation, nothing breaks). Front matter renders as a grey code block; Mermaid blocks stay visible as code (no webview).

## \[1.11.1\] – 2026-11-11

### Fixed

- Script files without a matching file name extension get syntax highlighting now (B13, user report): when the name-based guess finds no language, one line of the file is read and a shebang maps the interpreter to a GtkSource language – #!/bin/bash or #!/bin/sh without the .sh ending highlights as shell script, #!/usr/bin/env indirection is resolved and arguments are ignored. The mapping table covers sh/bash/dash/ash, python, perl, ruby, lua, awk, tcl, node, php and Rscript; without a shebang the plain text preview stays.

## \[1.11.0\] – 2026-11-11

### Added

- The media "more" button now mirrors the second column's state and carries a tooltip (user wish): while the tags view is open the button reads "less" (de "weniger") with the tooltip "Hide the second column", once the column collapses it reads "more" again with "Show all details in a second column". The flip covers every close path (toggle click, Escape, the column's close button, a collapsing refresh); the three former button blocks (photo EXIF, audio, video) share one new builder. Three new msgids (pot and de.po).

### Fixed

- REFERENCE.md: the MED-DOC-47 text fence (K5, lazy GStreamer init) was never closed – the MED-BITRATE-1 heading sat inside the open fence since the 1.3.0 round. The closing fence and a blank line are back in place.

## \[1.10.1\] – 2026-11-10

### Changed

- The archive button picks its icon via a fallback chain (user wish): archive-insert-symbolic or add-files-to-archive-symbolic when the theme ships one of them (both are app-specific File-Roller names, not standard), otherwise the standard symbolic list-add-symbolic. Checked per has_icon, so the icon stays monochrome and always exists in Mint themes.

## \[1.10.0\] – 2026-11-10

### Added

- New archive button (user wish): for a single Office, PDF, EML or Markdown file the toolbar shows an archive button (folder-move-symbolic) that moves the file to the configured archive folder – for example a Paperless "consume" directory. The folder is chosen in the settings ("Archive") and saved immediately; existing files in the target folder are never overwritten (numeric suffix). Without a configured folder the button opens the settings instead. Five new msgids (pot and de.po).

## \[1.9.0\] – 2026-11-10

### Added

- The print button now also works for PDF files (user wish): a PDF prints directly through the Poppler print path – no LibreOffice conversion hop. The button shows for a single PDF when poppler is available; office documents keep their cached/conversion flow.

## \[1.8.2\] – 2026-11-10

### Fixed

- The Dauerplay row-marker search crashed on Nemo's C list model: `NemoListModel.get_iter_first()` returns the `TreeIter` directly, not the `(ok, iter)` tuple of Gtk built-in models ("cannot unpack non-iterable TreeIter object"). The iteration now accepts both shapes, and the row match falls back to the URI string column (1) when the file object column (0) does not yield a URI (deploy feedback).

## \[1.8.1\] – 2026-11-10

### Fixed

- Dauerplay handover paths were dead on arrival: `previewer_render_media.py` used `Gio` (delete monitor, row-marker URI) without importing it – every such call raised `NameError`, silently swallowed by the guards. The delete-handover monitor never armed and Nemo's row marker never moved. `Gio` is now imported (deploy feedback).

## \[1.8.0\] – 2026-11-10

### Added

- Dauerplay moves Nemo's own selection row along (user wish): when the handover picks the next title (end of song or deleted playing file), the highlighted row in Nemo's file list jumps to that file and is scrolled into view – the playlist position is always visible. Works in list, compact and icon view; views showing another folder stay untouched.

## \[1.7.0\] – 2026-11-10

### Added

- Dauerplay now also advances at the END of a song (user wish): instead of pausing at the start, the end of the track hands over to the next audio file in the folder – same path as the delete-handover (alphabetically after the finished one, wrap-around). With the toggle off, the old pause-at-start behavior stays.

## \[1.6.1\] – 2026-11-10

### Fixed

- Dauerplay toggle crashed the audio preview on build (`TypeError: Button constructor cannot be used to create instances of a subclass ToggleButton`): `Gtk.ToggleButton` has no `new_from_icon_name` constructor in PyGObject. The button is now created with the plain constructor plus `set_image()` (deploy feedback).

## \[1.6.0\] – 2026-11-10

### Added

- Dauerplay for music files (user wish): a latching toggle button (media-playlist-repeat-symbolic) sits LEFT of the play button in the audio play bar. While it is on, every audio file you click in Nemo starts playing by itself – no Play click needed. The state survives re-renders (session-only, default off). If the currently playing file is deleted, a file monitor hands over to the next audio file in the same folder (alphabetically after the deleted one, wrap-around to the first); the handover runs through the normal selection path, so preview, buttons and playback stay in sync. One new string ("Auto-play files on selection").

## \[1.5.2\] – 2026-11-10

### Fixed

- E-mail printing did not WRAP long lines (deploy feedback on 1.5.1): Pango's default wrap mode breaks only at word boundaries, so an EML body line without spaces (typical after HTML conversion) ran off the paper. Both print steps now use WrapMode.WORD\\_CHAR – the drawn layout breaks lines exactly like the pagination step.

## \[1.5.1\] – 2026-11-10

### Fixed

- Markdown/EML printing crashed in the pagination step (deploy feedback on 1.5.1 candidate): the layout iterator method is called `at_last_line` in PyGObject, not `is_last_line` – the AttributeError aborted the print dialog. One-word fix in the text print path.

## \[1.5.0\] – 2026-11-10

### Added

- Print for Markdown and e-mail files (user wish): the toolbar print button now also appears for a single Markdown (`.md`, `.markdown`) or e-mail (`.eml`) file. Markdown prints as formatted Pango text (invalid markup falls back to plain text), e-mails print as header block (From/To/Cc/Date/Subject) plus body – no external converter needed, the pages are paginated and drawn with a Pango layout directly (the configured preview font size applies).

## \[1.4.0\] – 2026-11-10

### Added

- Print button for office documents (user wish): a printer button appears in the preview toolbar whenever a single office file is previewed (OpenDocument, OOXML, binary MS formats, RTF – and only when LibreOffice and Poppler are available). Clicking it prints the document: a cached LibreOffice PDF is used directly, otherwise the file converts in the background first (the same conversion and cache as the sharp office preview, the button dims meanwhile), then the GTK print dialog opens and the Poppler pages render at print resolution onto the paper. Two new strings ("Print document", "Could not convert the document for printing.").

## \[1.3.3\] – 2026-11-10

### Fixed

- The preview font size did not change LIVE (deploy feedback on 1.3.2): the text spin only saved and relied on the CSS reload, but the explicit-font previews carry the size in their font description since 1.3.2, so the open preview kept the old size until the next selection. The spin handler now follows the F25 line-spacing pattern: it debounces (400 ms), then writes the config once and re-renders the open text preview; the info table spin keeps saving only (its CSS rule restyles the tables live). The new quiet timer is initialized in the panel and cancelled at panel teardown like the F25 timer (F71 pattern).

## \[1.3.2\] – 2026-11-10

### Fixed

- The "Preview font size (px)" setting only changed Markdown previews (deploy feedback): every preview that passes an explicit font (plain text files, source code, e-mail bodies, the office text fallback) calls override\\_font, and a widget font override beats the F69 CSS class rule. The configured size is now baked INTO the font description itself (new util helper effective\\_text\\_font, fed by apply\\_font\\_size\\_css via \\_TEXT\\_SIZE\\_PX); the line-number margin measures with the same effective font, so the gutter follows the size as well.

## \[1.3.1\] – 2026-11-10

### Changed

- The secondary column opens 100 px wider by default (user wish): the standard width rises from 420 to 520 px; a manual divider drag still wins over the default, and the 320 px floor stays unchanged.

## \[1.3.0\] – 2026-11-10

### Added

- Audio preview: a bitrate row below the codec shows the kilobit value of the first audio stream; if the codec reports none (e.g. FLAC) the row falls back to file size over the duration as the average. MP3 files additionally state constant (CBR) or variable (VBR) bitrate: the Xing/Info/VBRI frame header proves the mode, and as a fallback the first and the last frame header are compared – the mode only appears where the frame scan proved it, other formats show the plain value.

## \[1.2.6\] – 2026-11-10

### Fixed

- Text based database files (deploy feedback, workman.db – the Workman CD player database is a plain-text keyword format): the dispatch passed EVERY .db/.sqlite/.sqlite3 file to the SQLite renderer, where the magic check failed and text files dead-ended in the "database could not be read" hint. The sqlite branch now requires the real file magic (new module helper \_is\_sqlite with \_SQLITE\_MAGIC) – a text based .db file falls through the normal chain and the B10 sniffer renders it as text, like .pub/.crt files; a binary .db without the magic lands in the generic preview instead of the misleading hint.

## \[1.2.5\] – 2026-11-08

### Fixed

- Opening a view widened the preview column by a few pixels, closing restored it exactly (deploy report on 1.2.4): the outer move accounted the shell's divider handle with the deprecated handle-size style property, which themes no longer write since GTK 3.20 - the legacy read reports the default 5 px while the separator's CSS min-width on themed systems is 1-2 px, so the outer divider moved the difference too far. The handle width now comes from the separator node's CSS min-width (paned path plus a standalone style context), and a one-shot calibration after each open measures the ground truth from the settled allocations (shell = column + handle + preview) and shifts the outer divider by the remaining difference - the preview is exact even when the CSS read fails.

## \[1.2.4\] – 2026-11-08

### Fixed

- Dragging the outer divider made the preview wobble (deploy report on 1.2.3): the shell size-allocate adjustor corrected the column only AFTER the children were allocated, so each drag frame painted the preview stretched before snapping back. The correction now rides the outer paned's notify::position, which fires BEFORE the layout: the column absorbs the delta in the same frame, the preview stays rock solid. Window resizes keep the pre-1.2.1 behavior again (the preview absorbs, the column keeps its width).
- Enlarging the preview swallowed the secondary column (its divider let the column shrink to zero width): the aux column carries a hard 320 px floor now (size request plus shrink=False), so the inner divider stops and the column always stays visible.

## \[1.2.3\] – 2026-11-08

### Fixed

- The divider interaction around the aux column is rebuilt (deploy report on 1.2.2): dragging the inner divider changed the column in the wrong direction and far too fast - the drag handler moved the outer divider synchronously, the shell origin wandered under the pointer and GTK computed ever growing deltas (runaway feedback). The handler is a pure recorder now: the inner divider is native GTK and only trades width between the column and the preview; no handler ever moves a divider. Dragging the OUTER divider (the left edge of the column) resizes ONLY the column now: a size-allocate adjustor on the shell shifts the column by the shell delta, so the preview keeps its width; programmatic divider moves (open, close, width apply, live panel width) hold the adjustor for exactly one cycle. The manual column width records every real divider change - inner drags and outer-divider resizes - within the session.

## \[1.2.2\] – 2026-11-08

### Fixed

- Nemo crashed as soon as any aux view opened (deploy report on 1.2.1: the settings button and the "more" buttons alike). Cause: since the shell became a Gtk.Paned, the \_host\_paned() walk-up met the shell itself as the panel's direct parent and returned the INNER paned instead of Nemo's outer divider - the "outer" move then set the position of the very paned whose notify::position had just fired, and the first allocation clamp turned that into a synchronous recursion (stack overflow). The walk starts above the shell now; a reentry guard (\_aux\_drag\_busy) keeps nested notifies away from the outer move as well.

## \[1.2.1\] – 2026-11-08

### Added

- The second column is freely width-resizable: the shell is a Gtk.Paned now and its divider drags the column width in both directions. The preview column keeps its width while dragging - the outer divider follows the drag delta synchronously. A manual width survives close/reopen and content refreshes within the session (it overrides the content measurement; the half-screen cap and the handle-size accounting stay).

## \[1.2.0\] – 2026-11-08

The "more" views move into the second column (F66, part 2; development branch: develop).

### Changed

- The EXIF, audio and video "more" views open in the aux column instead of popup windows (F66 part 2): the same two-column tag table with the same distances, live refresh on selection change - and the same click collapses the column again. One view per panel as before; the triggering "more" button mirrors the open state (the buttons are rebuilt per render, so the tint lives until the next selection).
- The aux framework re-labels its header per file: a refresh callback may return a (title, widget) tuple. Non-media selections close the tags column now (the former window kept the last file's tags); the settings view keeps staying open across selections.

## \[1.1.2\] – 2026-11-08

### Fixed

- The settings column was still narrower than its content and showed horizontal scrollbars (deploy report on 1.1.1; the preview column kept its configured width in every situation now). The pure content measurement (natural width + 32 px) undershot the running content on the user system. The column keeps a standard width of 420 px now - the size rule of the former settings window - and only grows beyond that when the content is wider; the dbg line logs the measured content widths next to the applied column width for verification.

## \[1.1.1\] – 2026-11-08

### Fixed

- Broken aux column layout (deploy report on the first 1.1.0 test: the preview column grew wider instead of keeping its width, the second column was only half visible and its content got a horizontal scrollbar). Cause: a Gtk.Revealer with a slide transition animates the width it reports while the transition runs - the synchronous divider moves of the growth strategy ran against the wrong requisition, the close move was clamped away and the preview column absorbed the freed space. The Revealer is gone; the column is a plain box that is shown and hidden directly, the divider moves while the column is still hidden (open) resp. after hiding it (close) - the layout is deterministic now, in a single allocation cycle.

## \[1.1.0\] – 2026-11-08

Second column instead of popup windows (F66, part 1; development branch: develop).

### Added

- Reusable second column (aux column, F66 – user outline): the settings open in a column LEFT of the preview column instead of a popup window. The preview column keeps its width; the panel grows leftwards by the content-driven column width (never beyond half the screen) and the close restores the exact former position. The same gear click collapses the column again, Escape and the column's close button work too; the gear button mirrors the open state. The column is a generic, reusable framework for the upcoming more views (1.2.0); it refreshes its content live on file change.

### Changed

- All visibility toggles (Ctrl+Alt+P, the Nemo toolbar button, the "show at start" setting) now switch the whole column shell – an open second column can never outlive the hidden preview column. The settings' four frames, their distances and the live saving behaviour are unchanged (1:1 from the former window).

## \[1.0.0\] – 2026-11-08

First stable release – all deploy tests from 0.65.5 up to 0.66.2 passed on the user system.

### Changed

- VERBOSE\_DIAG defaults to False now (release decision): the diagnostic dumps stay silent in daily use; set it to True in previewer\_util.py to investigate a new Nemo version or a new system. The step trace via NEMO\_PREVIEWER\_TRACE is not affected.

## \[0.66.2\] – 2026-11-07

### Fixed

- x-bit button unreliability (deploy feedback): the toggle now touches ALL THREE execute bits (u/g/o, mask 0o111) – a file that stayed executable through group or other (e. g. copied as 0755) looked like the button did nothing, and a bit set elsewhere could not be removed. State and toggle now match what the file manager shows.
- The button refreshes live now: a Gio file monitor on the previewed file catches permission changes made outside the extension (e. g. the properties dialog) – no re-selection of the file needed.

### Changed

- The red "executable" state is brighter: rgba(246,97,81,0.45) instead of the dark F65 red at a quarter alpha.
- The button icon tries gtk-execute first (user wish), falling back to system-run-symbolic and system-run.
- The tooltip texts dropped the "(owner)" suffix; the po files carry the adjusted msgids.

## \[0.66.1\] – 2026-11-07

### Fixed

- Deploy crash (F74, first attempt): Gtk.ActionBar.pack\_start() takes exactly ONE argument (the child) – unlike Gtk.Box it has no expand/fill/padding parameters, so the x-bit button call with five arguments raised a TypeError and the panel never docked. The button now packs with pack\_start(child), same call as the settings button.

## \[0.66.0\] – 2026-11-07

### Added

- Toolbar button that toggles the owner execute bit (F74, user wish): it only appears where it makes sense – for shebang scripts (any extension) and ELF binaries (magic check of the first four bytes); for everything else the kernel cannot execute the button stays hidden. Without the x-bit one click makes the file executable (u+x), while the bit is set the button shows a subtle red and a click removes it again (u-x). Group and other permission bits stay untouched, multi-selections hide the button, a failing chmod (read-only, foreign owner) stays a dbg line. Tooltips are translated via the po files.

## \[0.65.12\] – 2026-11-07

### Fixed

- Deploy feedback (reset button, fifth round – the layout-state dbg nailed it): after the reset jump the widget tree kept the OLD sizes – `box 634 px, h.upper 634 px, page 1 alloc 634 px` while every page had long been scaled to 317 px. queue\_resize is simply absorbed here: the follow-up allocation pass never runs, no matter whether it is queued from inside the resize or from an idle; only panel-driven resizes and SCROLLS re-allocate the subtree (the viewport re-allocates its child on every scroll – that is why scrolling "fixed" the view, it was never about the paint). \_pdf\_relayout now replicates the scroll's mechanism directly: it re-allocates the scrolled window's child viewport with its current allocation (alloc-needed flag set first), which re-allocates the page box and the pages at their new sizes and updates the adjustments; the state dbg line now shows before -> after values, so one line proves the fix per reset (`box 634 -> 317 px, h.upper 634 -> 333 px, page 1 alloc 317 px`). The one-behind lag during column drags disappears with the same change – every scaling pass fits its allocations immediately.

## \[0.65.11\] – 2026-11-07

### Fixed

- Deploy feedback (reset button, fourth round): the queue\_draw from 0.65.10 still did not flush the stale paint – the view only refreshed when a user event (mouse scroll) pushed GTK into processing its updates. \_pdf\_relayout now performs exactly what a scroll performs, from code: it fully invalidates the scrolled window's GdkWindow (recursive) and processes the updates synchronously, so the shrunk pages repaint in the same main-loop cycle instead of waiting for the next user event. It also logs the layout state (box allocation width, horizontal adjustment upper span, first page allocation) – one dbg line per reset that proves whether the widget tree already holds the correct sizes.
- The scroll hook now logs every event (`docs/_on_pdf_scrolled: pos …, page …, scaled N page(s) -> W px`), as requested for debugging the after-scroll behavior: position, computed page, how many pages it had to scale, and the target width. In a healthy run after a reset it should report `scaled 0` – the view must already be correct without scrolling.

## \[0.65.10\] – 2026-11-07

### Fixed

- Deploy feedback (reset button, third round – with screenshot): 0.65.9's dbg trail proved the scaling itself now runs completely and correctly on a reset jump (all pages end up at the target width, e.g. `751 px -> 317 px, 6 page(s)` with the background pass confirming `0 page(s)` left) – yet the view still showed the old, too-wide page, cut off on the right, until you scrolled once. The stale part was not the data but the paint: scaling happens inside the size-allocate handler of the resize pass, and the queue\_resize that `set_from_pixbuf` triggers there is deferred by GTK – the shrunk pages never get repainted until some expose event (any scroll) forces the redraw. \_pdf\_scale\_one now queues a draw right after setting the pixbuf, and \_apply\_pdf\_scale arms a one-shot idle (\_pdf\_relayout) that re-requests the page box layout and invalidates its paint after the resize pass – the view snaps into place immediately, no scrolling needed.
- The scroll hook now logs when it actually scales something (`docs/_on_pdf_scrolled: N page(s) -> W px`), so a debug log distinguishes a repaint fix (no line) from a scaling fix (line) – in a healthy 0.65.10 run neither should appear after a reset.

## \[0.65.9\] – 2026-11-07

### Fixed

- Deploy feedback (reset button, second round): the visible-first background pass from 0.65.8 showed no effect after the reset jump – page 1 fitted (it scales synchronously), but the remaining pages stayed at the old width until you scrolled once, which scaled them via the scroll hook. A big width jump (reset button, window resize) now scales the first pages synchronously with the jump itself – the column fits immediately, whatever the background pass does; small drag crossings keep the light K12 behavior. The scale passes gained dbg breadcrumbs (\_apply\_pdf\_scale/\_pdf\_scale\_step with widths, page counts and stale reasons), so the debug log now shows exactly what each pass did.
- Edge case found on the way: a PDF re-render at an unchanged width (e.g. an office conversion arriving after a resize) left page 1 at double width – the opening pass hit the 8-px threshold against the width remembered from the previous preview and returned early. \_render_pdf now forces the opening pass, so page 1 always fits after a (re-)render.

## \[0.65.8\] – 2026-11-07

### Fixed

- Deploy feedback: after the reset-width button snapped the column back, PDF/office pages stayed in an overflow state (horizontal scrollbar) and only settled page by page – the more pages, the longer it took; dragging was fine, because the 8-px threshold usually skips the rescale entirely. The reset jump now scales visible-first: the pages inside the viewport scale immediately (the column fits right away), the remaining pages follow in small idle batches in the background, and scrolling scales newly visible pages on the spot.

## \[0.65.7\] – 2026-11-07

### Fixed

- Deploy feedback (Mint 22.3 VM): the LibreOffice helper printed its messages straight into Nemo's terminal ("Warning: failed to launch javaldx – java may not function correctly", "Error: source file could not be loaded") – the spawned soffice inherited stdout and stderr from the Nemo process. Both streams now go to /dev/null, and a dbg hint in the conversion failure path names the likely cause.
- The failed conversions themselves traced back to the installation guide: it recommended only libreoffice-core, which ships no document filters at all – every headless conversion then fails with "Error: source file could not be loaded". INSTALL.md now installs the component packages libreoffice-writer/calc/impress/draw/math (they pull libreoffice-core in automatically).

## \[0.65.6\] – 2026-11-07

### Fixed

- Deploy feedback (Linux Mint 22.3): the reset-width button showed no icon – the fallback name arrow-right is not part of the preinstalled Mint-Y icon theme, and pick\_icon returned that name unchecked. The button's icon chain gains the standard navigation icons go-next-symbolic/go-next, and pick\_icon now verifies its fallback too – if the theme lacks that name as well, GTK's built-in image-missing is returned instead, so no button is ever left blank.

## \[0.65.5\] – 2026-11-07

### Fixed

- Audit finding F71: the debounced render timer (F2) and the line-spacing quiet timer (0.65.4) were not cancelled when the panel was destroyed – the one-shot callbacks could fire into the dead widget tree for up to 400 ms and produce GTK warnings on stderr. The destroy handler now cancels both timers, and the worker deliveries (image/media probe) test \_destroyed before packing anything.
- Audit finding F72: the media player bar was the only area of the widget inventory without tooltips – the icon-only play/pause button and the seek slider read as two nameless controls to screen-reader users. Both carry tooltips now; the play button tooltip follows the state (Play/Pause). Three new msgids in po/nemo-previewer.pot and po/de.po (German: Wiedergeben, Pausieren, Wiedergabeposition).

### Changed

- Audit finding F70: the LibreOffice conversion cache (\~/.cache/previewer) grew without limit – every distinct office document left a permanent PDF. The cache is now capped at 256 MB in total: after every successful conversion office\_cache\_evict() removes the oldest cache files first.
- Audit finding F73: the installation guide now declares Python 3.8 or newer as the minimum (the syntax floor is lower; every distribution that ships Nemo 3.x already carries a newer Python).

## \[0.65.4\] – 2026-11-07

### Fixed

- ICS event cards stood at odds: the label column (Start/End/Location/Description) had only a minimum width, so cards with fewer rows – e.g. without a description – shifted their table. One size group per file now gives every card the same label column; the widest label wins.

## \[0.65.3\] – 2026-11-07

### Fixed

- Image previews fell behind when the panel width changed fast (divider drag, the reset arrow): all registered images were rescaled synchronously on every resize event. The rescale now runs generation-guarded in idle steps like the PDF path – a newer resize cancels older passes instead of queueing scale calls.
- The line spacing setting froze the UI and could crash the settings window: every spin tick wrote the config file and fully re-rendered the text preview. The value now lands in memory at once; config write and re-render happen once, after the spin goes quiet (400 ms).

## \[0.65.2\] – 2026-11-07

### Fixed

- Startup crash: the provider description in previewer.py (\_get\_name\_and\_desc) lost its concatenation operator when the string was marked for translation in 0.65.0 – Python raised a SyntaxError and Nemo never loaded the extension. The list is built with explicit + again.

## \[0.65.1\] – 2026-11-07

### Changed

- Translations without compiling: po/de.po ships with the deployment (copied to nemo-previewer-modules/po/) and is parsed automatically at startup – the language follows the system locale via GLib.get_language_names(), so a German desktop shows the German UI out of the box. A compiled .mo in locale/<lang>/LC_MESSAGES is now an optional override; without po/de.po the UI stays English.

## \[0.65.0\] – 2026-11-07

### Added

- Translations: GNU gettext infrastructure – all user-visible strings (labels, tooltips, hints, window and dialog titles, buttons) are marked for translation; without a compiled catalog the UI stays English.
- German translation: po/nemo-previewer.pot (template) and po/de.po with all 189 msgids; compiled with msgfmt into locale/de/LC_MESSAGES (see INSTALL.md "Translations").

### Changed

- Pre-i18n German leftovers became English msgids: the vCard TEL fallback "Telefon" is now "Phone" (with "Telefon" as its German translation), the EPUB guard exception "DOCTYPE im OPF" is now "DOCTYPE in the OPF (R10 entity guard)".

## \[0.64.0\] – 2026-11-07

### Changed

- EML attachments: each row gets a checkbox before the name and the button extracts only the checked attachments ("Extract selected attachments"; without a selection it shows a hint instead of the folder chooser).
- EML attachments: the list keeps at most five rows visible; longer lists scroll inside the attachment box.

## \[0.63.0\] – 2026-11-07

### Changed

- Multi-selection (K6) no longer previews the first selected file: the preview column only shows the number of selected items ("N items selected"); a single selection previews as usual.

## \[0.62.1\] – 2026-11-06

### Fixed

- The two font size spins (F69, 0.62.0) started at 0: one step up to 1 made the preview jump from the system default size to 1 px, which looked like a bug. Both spins now start pre-filled with the detected system font size (`\_system\_font\_size\_px`, measured from a fresh TextView, points converted at 96 dpi); 0 stays selectable as the explicit "theme default".

## \[0.62.0\] – 2026-11-06

### Added

- Two font size settings (F69): "Preview font size" scales the text previews (plain text, Markdown, source code) and "Info table font size" scales the metadata tables in the preview and in the "more" windows (EXIF/audio/video tags, packages) – both as px spins in the settings, 0 keeps the theme's normal size. Applied via CSS classes (`\_apply\_font\_size\_css`), so a change restyles open previews and windows live, without re-rendering.

## \[0.61.0\] – 2026-11-06

### Added

- Parser selftest without Nemo (F1): `python3 previewer\_panel.py --selftest` builds four synthetic fixtures in a temp dir (Markdown, EPUB, MOBI, TrueType) and checks them against the parsers – one PASS/FAIL line per test, a summary line and exit code 0/1. Regression base for md/epub/mobi/font changes.

### Fixed

- `\_mobi\_records` read the PalmDB record offsets as three bytes instead of four: on real MOBI files record 0 started at offset >> 8, so the MOBI header and with it the EXTH author were never parsed – MOBI previews showed the title (it comes from the PalmDB name field) but never an author. The first selftest fixture exposed this.

## \[0.60.1\] – 2026-11-06

### Fixed

- PDF and office previews lagged while dragging the preview column back to a smaller size: every page re-scaled synchronously on each width change, starving the main loop, and the still-too-wide pages wobbled in the viewport. Page 1 now scales synchronously and the remaining pages follow in idle packets (`_pdf_scale_step`, K12).

## \[0.60.0\] – 2026-11-05

### Changed

- ICS events render as vCard-style cards with frame and drop shadow (`_vcard_card_draw` reused); event details appear as a title/value table with the title column pinned to 75 px via the new `title_width` parameter of `pack_meta_grid`.

## \[0.59.2\] – 2026-11-05

### Fixed

- K11 (nachgelegt) – the dashed undershoot lines are REALLY gone now: the first attempt (0.59.1) put the CSS provider on the panel's own style context, but a provider there never reaches the scrolled windows' contexts – the rule simply never applied. The provider now goes to the screen (add\_provider\_for\_screen), and the rule is scoped to the previewer panel by widget name: `#previewer-panel undershoot, #previewer-panel .undershoot { background-image: none; background-color: transparent; }`. It is installed once per process; Nemo's own windows keep the theme look.

## \[0.59.1\] – 2026-11-05

### Fixed

- K11 – no more dashed undershoot lines at the edges of scrollable previews (user finding): GTK adds undershoot hint nodes at every edge where content can still be scrolled into view, and the active theme paints them as dashed lines – at the start only below, in the middle above and below, at the end only above. A CSS rule on the panel (background-image: none / background-color: transparent for undershoot.top/right/bottom/left) hides them preview-wide; Nemo itself and the extension's separate windows keep the theme look.

## \[0.59.0\] – 2026-11-05

### Added

- F11 – WOFF1 fonts (.woff) in the font preview: the zlib-compressed tables are unpacked and rebuilt into a plain sfnt (pure byte work, no web toolkit), parked in the font temp dir and registered with Fontconfig for this process – the waterfall shows the real family. WOFF2 (.woff2, Brotli-compressed) is deliberately not supported; it gets a clear hint instead of a preview.
- F11 – TTC collections show EVERY font: each face of the collection gets its own bold header (family – style) and its own waterfall, re-wrapping live on column resize like the single fonts (F68); capped at 8 faces with a remainder hint. Before, a .ttc only showed the first face. The panel dispatch routes .woff to the font renderer, and the sample-text setting applies to it as well.

## \[0.58.3\] – 2026-11-05

### Fixed

- F68 – font waterfall re-renders LIVE while the column divider is dragged (user bug report): the sample text re-wraps at the new width immediately and the point sizes on screen stay constant. Before, the surface was rendered once at the width the preview had when the font was selected and only scaled afterwards – dragging the column wider grew the font faces while the line wrap kept the old width until the font was re-selected. The panel's size-allocate handler now calls \_apply\_font\_scale (like the PDF pages), which rebuilds the waterfall via the new helper \_font\_waterfall\_pixbuf.

## \[0.58.2\] – 2026-11-05

### Changed

- F54 – e-mail headers restyled (user request): the labels are bold, the values italic, and the subject row sits BELOW the date row (order: from, to, Cc, date, subject). The central table helper pack_meta_grid grew the optional bold_keys/italic_values parameters for that – the other info tables keep their dim look.
- F54 – mails WITHOUT a readable text body now render like a mail with text: the body area is always built (empty if need be), the "No readable text body found" hint is gone.
- F54 – the attachment list is a two-column table now (user request): column 1 the file name (ellipsized in the middle, tooltip with the full name), column 2 the human-readable size (dim, END-aligned; "unknown" if undecodable) – icon and content type are deliberately not shown anymore.

## \[0.58.1\] – 2026-11-05

### Fixed

- F54 – no more "File trimmed" on large e-mails: the whole .eml is parsed (user request: a big mail stays big) – the attachment list is complete, the sizes are exact, and the extraction reads the whole file as well. The 0.9.2 EML read cap is gone.
- F54 – the attachment list now sits directly above the toolbar in EVERY mail (packed from the bottom of the preview) – HTML-only mails no longer push the list to the top of the preview.

## \[0.58.0\] – 2026-11-05

### Added

- F52 – ICS calendar files (.ics) as an event list: every VEVENT becomes its own card with a bold summary and Start/End/Location/Description rows, stacked scrollable below each other with a 50-event cap and a remainder hint. The parser unfolds RFC 5545 continuation lines and formats DATE and DATE-TIME values readably (all-day events show the date only; times appear exactly as stored, no timezone conversion).
- F54 – EML attachments: the e-mail preview lists every attachment with name, size and type and offers an "Extract all attachments" button. It opens a folder chooser and writes the files with conflict-free names (existing files get a numbered suffix); the extraction re-reads the file with a 64 MB budget, and oversized files produce a warning that the last attachment may be incomplete.

## \[0.57.0\] – 2026-11-05

### Changed

- K5 – lazy GStreamer initialization: Gst.init and the GStreamer import no longer run when the extension loads at Nemo start – they run on the FIRST audio/video preview and are cached afterwards. Nemo starts measurably faster on systems with GStreamer installed, and sessions that never preview media never touch GStreamer at all. The audio/video preview branches behave exactly as before, including the install hint when gir1.2-gst-plugins-base-1.0 is missing.

## \[0.56.1\] – 2026-11-05

### Fixed

- F2 – deploy fix: \_is\_heavy crashed with "TypeError: can only concatenate tuple (not set) to tuple" on EVERY selection, leaving the preview dead – \_OFFICE\_EXTS is a set (built for the "in" lookups of the render switch) and cannot be concatenated with a tuple. The set is now wrapped with tuple() before the endswith concatenation. Lesson recorded: check the type of imported constants before concatenating them.

## \[0.56.0\] – 2026-11-05

### Added

- F2 – render debounce for heavy previews: PDF, Office, audio and video files no longer start their render on every selection change. The render waits 400 ms of selection quiet, and every new selection restarts that window – fast browsing through the file list therefore never fires renders whose result is thrown away immediately (full PDF parses, LibreOffice conversions, GStreamer pipelines). Light formats (text, images, folders …) keep their immediate preview, and the panel keeps the previous preview visible during the short quiet window.

## \[0.55.1\] – 2026-11-05

### Fixed

- F24 – the line numbers sat slightly too high: they are drawn in 80 % of the text font size but were placed at the top edge of the line box, so the smaller glyphs were offset upward against the text. Every number is now centered vertically on the text area of its line. With F25 line spacing active the centering accounts for the extra space (get\_line\_yrange counts the pixels-above space at the top of the line box) – the numbers stay centered on the text, not on the enlarged box, at every spacing value.

## \[0.55.0\] – 2026-11-05

### Added

- F25 – line spacing for text previews: the settings "Text files" frame gains a "Line spacing (px)" spin (0–12, step 1). The value is saved immediately and applied live to the current text preview – no restart, no re-open needed. Technically a GtkTextTag (pixels-above-lines) applied over the whole buffer via build\_text\_view's new spacing parameter; the clipboard stays untouched. 0 keeps the normal line height. Unlike the line numbers the spacing applies to ALL TextView previews (plain text, Markdown, e-mail, e-book, font), because \_text\_view passes the config value centrally.

## \[0.54.1\] – 2026-11-05

### Fixed

- F65 – debug output was written to stdout even with the toggle off: "debug logging" now gates ALL debug output. With the toggle and NEMO\_PREVIEWER\_DEBUG off, dbg writes NOTHING – neither the log file nor the terminal; the terminal deploy test therefore runs as NEMO\_PREVIEWER\_DEBUG=1 nemo. The entry point's version-mismatch warning stays visible in every mode (plain print, not dbg).
- F65 – the recording dot did not appear in the header: \_update\_rec\_dot now uses show()/hide() instead of set\_visible, and the icon is resolved via pick\_icon with the media-record fallback so the dot renders even in themes without media-record-symbolic.

## \[0.54.0\] – 2026-11-05

### Fixed

- F65 – the debug logging toggle could not switch logging OFF during the session: the flag OR-ed in its own old state, so once on it stayed on until the next Nemo start. set\_debug\_log now recomputes live from the env var and the toggle – OFF stops the file logging immediately; only NEMO\_PREVIEWER\_DEBUG=1 still overrides the toggle.

### Added

- F65 – red recording dot in the preview header: visible exactly while debug logging is active (standard media-record-symbolic icon, recolored red via CSS), switches live with the toggle in both directions. With the env var set it stays visible even when the toggle goes OFF – logging is still on then.
- F65 – log retention: previewer.log and previewer.log.old are deleted at every panel start once their mtime is older than 7 days (DEBUG\_LOG\_MAX\_AGE) – logs never linger on disk forever, even with logging off afterwards.

## \[0.53.0\] – 2026-11-05

### Added

- F65 – debug logging as a setting: a new "Debug logging (write log file)" toggle in the settings "General" frame (config key debug\_log). When on, every dbg line is mirrored into ~/.local/state/nemo-previewer/previewer.log (XDG\_STATE\_HOME honored) with a timestamp and a per-session version header; the file rotates at 512 KB, keeping exactly one .old backup. The environment variable NEMO\_PREVIEWER\_DEBUG=1 always wins over the toggle – a power-user one-shot without touching the settings. dbg keeps writing to stdout in every mode, so terminal deploy tests stay identical.

## \[0.52.4\] – 2026-11-04

### Removed

- Dead code (cleanup round, behavior unchanged): the unused constant MAX\_EBOOK\_CHARS in previewer\_util.py (leftover from the e-book cap rework – the e-book renderers cap via MAX\_TEXT\_LINES/MAX\_TEXT\_BYTES); the unused import PANEL\_MIN\_WIDTH in the entry module previewer.py (the constant itself stays – panel and toolbar use it); the unused Gdk import in previewer\_panel.py including its gi.require\_version line.

## \[0.52.3\] – 2026-11-04

### Fixed

- F63 – the reset-width button jumped back to the hardcoded default width (350 px) instead of the width configured in the settings. \_panel\_width holds exactly that configured value (set by the settings spin button and the config load; dragging never updates it), so the handler now restores the live width to \_panel\_width without overwriting it – no config write, and the tooltip now reads "Reset preview column to configured width".

## \[0.52.2\] – 2026-11-04

### Changed

- F63 – icon fallback chain (user hint): sidebar-collapse-right is not part of the standard icon themes. The chain now runs sidebar-collapse-right-symbolic → arrow-right-symbolic (nearest equivalent, keeps the symbolic icon discipline) → arrow-right as the absolute last resort.

## \[0.52.1\] – 2026-11-04

### Fixed

- F63 – the reset-width button did nothing: the no-op guard compared \_panel\_width, which dragging the divider has not updated since 0.41.0 – so the guard always saw the default and returned. It now measures the live column width (window width minus divider position) and logs the jump via dbg.

### Changed

- F63 – icon (user wish): sidebar-collapse-right-symbolic instead of zoom-fit-best-symbolic; fallback sidebar-collapse-right, then zoom-fit-best-symbolic.

## \[0.52.0\] – 2026-11-04

### Added

- F63 – Header: new button right next to "Open with the default application" that resets the preview column to the default width (350 px) with a single click – saved to the config (persists across restarts) and applied live. Symbolic system icon via pick\_icon: zoom-fit-best-symbolic, fallback view-restore-symbolic, then edit-undo-symbolic; tooltip "Reset preview column to default width".

## \[0.51.3\] – 2026-11-04

### Changed

- F50/F61/F62 – "more" window follows the selection (user wishes): the window is kept above the file window (set\_transient\_for – it can no longer sink behind Nemo); while it is open, selecting another media file refreshes it automatically, without clicking "more" again. Manual clicks still focus the window, the automatic refresh never steals focus. Non-media selections leave the window as it is.

## \[0.51.2\] – 2026-11-04

### Changed

- F50/F61/F62 – One "more" window only (user wish): while the tag window is open, a "more" click on another file updates it (new title, cleared store, "collecting" placeholder, brought to the front) instead of opening a second window. A generation counter discards results of outdated workers, so fast clicking never mixes rows of two files; after closing the window, the next click builds a fresh one.

## \[0.51.1\] – 2026-11-04

### Changed

- F50/F61/F62 – Tag table design (user wishes): subtle vertical separator between the tag and value columns as well (grid lines BOTH); tag names bold (weight 700 = PANGO\_WEIGHT\_BOLD), values italic (style 2 = PANGO\_STYLE\_ITALIC) – both via renderer properties, no extra Pango import. Applies to all three media "more" windows.

## \[0.51.0\] – 2026-11-04

### Added

- F62 – Video preview: "more" button below the info table opens the shared tag table window with ALL tags of the video file. exiftool delivers the raw tag set per container – QuickTime/MP4 atoms, Matroska, AVI RIFF, WebM – so the tags differ between formats by design, like with photos (F50) and music (F61).

### Changed

- F50/F61/F62 – The window-and-worker twins \_on\_exif\_more/\_on\_id3\_more became one-line delegates; the shared logic lives in the generic \_on\_tags\_more handler now (photo, audio and video differ only in their window title).

## \[0.50.2\] – 2026-11-03

### Fixed

- F61/F50 – Media "more" windows crashed on open: the PyGObject build on the deploy system does not map Gtk.TreeView.set\_enable\_grid\_lines (AttributeError). The grid lines go through set\_property("enable-grid-lines") now; if the property is missing too, set\_rules\_hint(True) adds subtle alternating row banding instead – every step dbg-logged.

## \[0.50.1\] – 2026-11-03

### Changed

- F61/F50 – Media "more" windows: both windows share one two-column tag table now (helpers \_tags\_table\_window and \_exiftool\_tag\_rows). The EXIF window of the photo preview renders tabular too – the monospace TextView variant is gone; unified 500-row cap (was 2000 lines). Design (user wishes): subtle horizontal grid lines, 10px inner padding, colons after the tag names; a "collecting" placeholder row shows until the worker delivers.

## \[0.50.0\] – 2026-11-03

### Added

- F61 – Audio preview: "more" button below the info table opens a window with ALL tags of the music file in tabular form (two-column Gtk.TreeView: tag/value; value cells wrap, columns resizable). exiftool delivers the raw tag set per format – ID3 (MP3), Vorbis comments (FLAC/OGG), QuickTime atoms (M4A), RIFF INFO (WAV) – so the tags differ between file formats by design. Without exiftool the preview shows an install hint (Debian package libimage-exiftool-perl) instead of the button.

## \[0.49.1\] – 2026-11-03

### Fixed

- Window rule: the windows came out full-height – set\_default\_size was overridden by the content's natural size. center\_window now reads the height from the primary monitor's geometry (current resolution, minus 40 %; fallback: monitor 0) and enforces it after mapping via GLib.idle\_add + resize (one-shot); the detected monitor resolution is dbg-logged.

## \[0.49.0\] – 2026-11-03

### Added

- Window rule (user request 2026-11-03): all opening windows of the extension appear centered on the screen and carry ~60 % of the screen height as their height – central helper center\_window(win, width) in previewer\_util.py (height = int(0.6 × Gdk.Screen height), Gtk.WindowPosition.CENTER, defensive try/except); REFERENCE.md gains the UT-DOC-15 entry.

### Changed

- Settings window and EXIF "more" window use the helper (420 / 560 wide) instead of their fixed default sizes.

## \[0.48.3\] – 2026-11-02

### Changed

- F50 – EXIF details window: 10px inner padding via the TextView left/right/top/bottom margins – the scrollbar stays flush at the window edge (padding, not margins).

## \[0.48.2\] – 2026-11-02

### Fixed

- F50 – exiftool window: replace the GLib spawn with a worker thread and subprocess.Popen (ARGV list, no shell; stderr merged in; buffer fed via GLib.idle_add) – PyGObject's spawn_async_with_pipes return tuple varies by version (first a ValueError on unpack, then EBADF from indexed fd fields).

### Changed

- F50 – The "more" button sits 10px down and 10px right of the table edge (margins).

## \[0.48.1\] – 2026-11-02

### Fixed

- F50 – The "more" button keeps its button frame (NORMAL relief) – before, it looked like plain text until hover.
- F50 – exiftool spawn: index the spawn result (res[0]..res[3]) instead of a 4-value unpack – PyGObject tuples vary in size and the unpack raised "too many values to unpack (expected 4)".

## \[0.48.0\] – 2026-11-02

### Added

- F50 – Photo preview: "more" button in the 40% info area opens a window with ALL EXIF details via exiftool, raw but formatted (monospace read-only view, capped at 2000 lines); without exiftool the info area shows an install hint (Debian package libimage-exiftool-perl) instead of the button.

### Changed

- F50 – Photo info table ends at ISO: the XMP custom fields leave the table (Location stays); all details live in the "more" window now.

## \[0.47.0\] – 2026-11-02

### Changed

- F49 – All files in English: every remaining German UI string, exception, dbg message and comment translated across all eight modules; the German identifier farbe/\_surface\_css\_farbe in previewer\_panel.py became color/\_surface\_css\_color, and the EXIF dict keys in previewer\_render\_media.py were renamed producer and consumer side (Camera, Date taken, Exposure time, Aperture, Focal length, Coordinates, Dimensions); planned.md stays German deliberately (user decision 2026-11-02).
- F49 – All 250 function and class docstrings migrated from the code into REFERENZ.md (English translations): each def/class now carries a `# → REF <MODULE>-DOC-n` marker above it, only the module head docstrings stay in the code (version anchors). New entries: ENT-DOC-1…20, UT-DOC-1…14, TB-DOC-1…15, DOC-DOC-1…19, SEL-DOC-1…26, TXT-DOC-1…86, PAN-DOC-1…30 and MED-DOC-1…40 – REFERENZ.md grows from 144 to 300 entries.

### Added

- previewer\_render\_text.py: \_render\_sqlite now logs the table count on success (dbg "%d tables") – previously only the error path had a message.

## \[0.46.0\] – 2026-11-02

### Added

- F8 – CSV as a real table (Gtk.TreeView): the module detects the delimiter AND the header row itself (user requirement – the column/cell separator is never guessed from the file name); csv.Sniffer tries comma, semicolon, TAB and pipe against the first lines; 4-MB read cap, 1000-row preview, columns sortable by click and resizable.
- F6 – SQLite databases (.db/.sqlite): table list with columns and row counts; the structure comes from the schema (sqlite_master, PRAGMA table\_info), opened guaranteed read-only (PRAGMA query\_only); a magic check sends foreign .db files to the open hint; a progress cap stops endless COUNT scans (F60 lesson) – such counters show "…".

## \[0.45.1\] – 2026-11-02

### Fixed

- F60.1 – Package preview sharpened (user test of 0.45.0): (1) invalid header on some .deb – the compression used to be guessed from the ar member NAME; depending on the tool, those names carry IEEE slashes ('control.tar.gz/'), and zst names escaped the switch entirely. \_tar\_sniff\_mode now sniffs the magic bytes (gzip/xz/zstd) of the member itself, and ar names are stripped of trailing slashes. (2) Large packages took long to appear because the icon hunt ran before the info table and decompressed up to 48 MB of payload – the budget now sits at 8 MB: the preview arrives within fractions of a second, the icon stays best effort (huge payloads show the placeholder).

## \[0.45.0\] – 2026-11-02

### Added

- F60 – Package preview (DEB, RPM, Arch): package files get their own preview – 40 % icon on top, 60 % info table below, scrollable, because package info (description, dependencies) easily outgrows the area. All with built-ins: .deb is read as an ar archive (control file from control.tar.gz/xz), .rpm via struct (lead, signature and main header at the start of the file), Arch packages (.pkg.tar.xz, AUR builds) via .PKGINFO in the tarball. Only set fields are shown: package name, version, architecture, section/group, short and long description or summary, installed size, dependencies (RPM without rpmlib/config/rtld internals), recommends or optional dependencies, license, maintainer, homepage. The icon on top comes best effort from the payload (first matching app icon, 48 MB decompression budget), otherwise a drawn package placeholder shows the format signet (DEB/RPM/PKG). pack\_meta\_grid packs values multi-line since F60 (wrap=True) instead of ellipsize. Limits (built-ins): zstd is off limits – control.tar.zst and .pkg.tar.zst as well as the RPM cpio payload stay out; the preview then shows the open hint or the placeholder. PKGBUILD/.SRCINFO are text files and run through the text preview.
## \[0.44.0\] – 2026-11-02

### Changed

- F59 – E-book preview rebuilt (user request): The preview column splits like images into 60 % top / 40 % bottom. The top shows only the embedded cover (EPUB from the manifest, FB2 from the base64 binary); without a cover \_ebook\_placeholder draws a portrait image (book cover skeleton, theme-neutral like the vCard placeholder). Below sits the info table as for image files – only rows with set tags: book title, author, part of a series (EPUB: calibre:series or EPUB3 belongs-to-collection with group-position; FB2: sequence with number), page count (only if the OPF carries a page-count meta – not a standard tag), e-book format, language. The text preview is gone: it rendered poorly, the book info is fully sufficient. Side effect: without text extraction HUFF/CDIC no longer blocks – title and author now show for AZW files too (the preview shows the placeholder cover; MOBI covers sit as a REC entry and are addressed differently).

## \[0.43.0\] – 2026-11-02

### Fixed

- R10 – XML entity guard (security audit): \_xml\_dtd\_rejected in previewer\_util checks the first 64 KB for DOCTYPE/ENTITY declarations before any xml.etree parsing and rejects them – a "Billion Laughs" document can no longer freeze the preview or blow up memory. Protected: EPUB-OPF, FB2, .contact (previewer\_render\_text.py) and Office XML (previewer\_render\_ docs.py); EPUB container.xml is read via regex and was never affected; defusedxml deliberately not pulled in (built-ins).
- R11 – FB2 read cap (security audit): \_fb2\_data reads at most \_FB2\_FILE\_CAP (8 MB) instead of ElementTree.parse(path) (whole file) and parses from the buffer – like EML/vCard, every format now has a cap; truncated giant files run into the open hint instead of memory pressure.

## \[0.42.2\] – 2026-11-02

### Fixed

- B10 – Reliable text-file detection (user finding): The sniffer now decides as the last instance before the generic preview based on CONTENT – readable files with extensions whose guessed MIME was neither text/\* nor "opaque" (.pub, .crt, .csr, .pref …) now see the text preview instead of just an icon; \_OPAQUE\_TYPES is gone, known binary types (zip, gzip, x-tar, x-7z, x-rar, x-executable, x-sharedlib …) sit in the blacklist \_SNIFF\_BINARY\_MIMES; \_sniff\_is\_text gained the UTF-8 decoding probe as a second criterion (8-bit density without valid UTF-8 ≥ 30 % → binary); each sniffer hit logs a dbg line with the guessed MIME.

## \[0.42.1\] – 2026-11-01

### Fixed

- SyntaxWarning on loading previewer\_render\_text.py removed: The docstring of \_md\_split\_cells named the backslash-masked table bar as an escape sequence in plain text; the note is now spelled out.
- Log flood of the selection diagnostics tamed (user decision): The ATK probes of the fallback chain (collect, \_read\_atk\_ states, \_read\_atk\_focused in previewer\_select.py; rec in previewer.py) are silent (pass) again as up to 0.41.0. Nemo 6 does not provide the ATK selection API on ScrolledWindowAccessible – the exceptions are expected and repeated on every selection-changed. All other suppressed messages from 0.42.0 remain.

## \[0.42.0\] – 2026-11-01

### Changed

- Spaghetti audit round 2 (refactoring, behavior unchanged): The four remaining god functions are decomposed – folder preview (\_render\_folder into icon, row and scroll helpers), e-book trio (EPUB/FB2/MOBI one parse helper each), EXIF formatting (one helper per topic block) and the markdown tables (cell/row/width helpers). The cross-mixin helpers pack\_hint, pack\_meta\_grid, cover\_round\_path, build\_scaled\_image and build\_text\_view now live in previewer\_util instead of the panel mixin. Silent pass swallowers in except blocks now log the suppressed exception via dbg() – broken files give themselves away in the log instead of staying silent.

## \[0.41.0\] – 2026-11-01

### Changed

- Column width (user request, release polish): The default width of the preview column is now 350 px instead of 300 px. Dragging the divider now applies to the running session only and no longer changes the start width – the value entered in the settings dialog is the only authority, applied at every start. The "default/current" hint line next to the width field is gone.

## \[0.40.0\] – 2026-11-01

### Changed

- Spaghetti audit round 1 (user assignment "check the entire code for spaghetti code"): God functions decomposed – the settings dialog builds from four section helpers (general, text files, documents, fonts) instead of one 171-line function, \_render\_office\_thumb reads package data and the no-ZIP hint via two helpers with early returns instead of 13 nesting levels, and \_apply\_scale scales through the new per-image helper \_scale\_item (depth 12 → 5). The F46 diagnostics machinery is removed (\_dbg\_pixels with pixel probes and panel scan, \_dbg\_list\_margins, GdkWindow flag in the folder log line) – F46 has been solved since 0.31.11; the functional background painters, the CSS rule and the folder icons diagnostics line remain. Behavior unchanged.

## \[0.39.0\] – 2026-11-01

### Changed

- Tightening round (user request "tighten the code without breaking functions"): Dead code removed – the Nemo C selection API (dlopen of libnemo-private, doomed on Nemo 6 because it is statically linked) including the GI cascade (route 2), four unused functions (\_read\_size, find\_paned\_above, find\_slot\_box, content\_type\_description) and repeated blank lines; ATK guard and office error note consolidated into shared helpers, the remaining diag() lines translated to English (K8 done). 321 lines saved – behavior unchanged: the class vtable remains the primary selection source.

## \[0.38.1\] – 2026-11-01

### Fixed

- Light mode edge on the left fixed (F46 XI, user finding): Two color bugs in previewer\_panel.py – the fallback derivation in \_paint\_background was inverted (light foreground produced a light instead of a dark base and vice versa – in light mode the fallback painted almost black), and the CSS fallback in \_apply\_surface\_css was hardcoded to rgb(56,56,56); both derivations are now contrast-correct and FG-derived.

## \[0.38.0\] – 2026-11-01

### Changed

- Debug log in English (user request): All debug output (dbg lines) of the eight Python files is translated to English and slightly shortened – technical terms, version and F markers as well as the TRACE prefixes remain; docstrings and UI texts untouched.

## \[0.37.0\] – 2026-11-01

### Changed

- Comment cleanup (user request): All # comments of the eight Python files are trimmed to the essentials (at most two lines per block) and translated to English – function and bug markers (F numbers), version notes and REF references remain; docstrings and module headers untouched.

## \[0.36.0\] – 2026-11-01

### Changed

- Module headers cleaned up (user request): The docstrings of all eight Python files now contain only the extension name (nemo-previewer), the file name with version number and an at-most-three-line short description in English. The previous STAND histories (some over 90 lines: version and F notes, usage and technique sections) are removed from the files – the version history lives in changelog.md, the technical notes in REFERENZ.md.
## \[0.35.0\] – 2026-11-01

### Changed

- Module subfolder nemo-previewer-modules (user request): The extension folder is tidied up – the seven module files (previewer\_panel, previewer\_select, previewer\_util, previewer\_toolbar, previewer\_render\_media, previewer\_render\_docs, previewer\_render\_text) now live in the subfolder nemo-previewer-modules; only the entry file previewer.py stays directly in the extension folder (Nemo loads only there). The entry puts the subfolder on the import path before the imports – and AHEAD of the extension folder, so flat old copies never win; a new log line "Module dir: …" confirms the path. INSTALL documents copying, upgrading (including cleaning up flat old copies) and uninstalling in the new layout (→ REF ENT-MODDIR-1).

## \[0.34.1\] – 2026-10-31

### Fixed

- Black left edge of the preview column in light mode (F46 X, user finding): The narrow strip between file view and preview belongs to the handle window of the injected Gtk.Paned – GTK paints no background there by itself; in dark mode black sat on dark gray (invisible), in light mode a black frame showed. A draw hook on the Paned now paints the area with the same chain color as the panel (→ REF PAN-BG-2).
- Preview toggle inactive at startup (F40 follow-up, user finding): The button for the preview column in Nemo's toolbar did not reflect the open state. notify::visible only fires on changes – but the panel is already visible when the button is packed (the injection calls show all), so the button never caught up. It now synchronizes directly when packed (set active before connecting, fires nothing) (→ REF ENT-TOGGLE-1).

## \[0.34.0\] – 2026-10-31

### Fixed

- Waterfall text color follows the theme (F12, user finding): In the font preview the waterfall text was black – also in dark mode, where black text on dark gray was barely readable. Cause: StyleContext.get\_color() requires the state argument in GTK3; the old argumentless call ALWAYS raised a TypeError that the surrounding except block swallowed, so the fallback (almost black) stayed. The call now reads get\_color(Gtk.StateFlags.NORMAL), the same theme color as the folder icons (→ REF TXT-FONT-2).

### Added

- Configurable waterfall sample text (F12, user request): The text of the font waterfall is no longer hardwired in the source. New "Fonts" section in the settings dialog with a text field – entries save immediately (config key font\_sample\_text, default remains the classic sentence) and rebuild a just-displayed font live; empty text stays unsaved (→ REF TXT-FONT-2).

## \[0.33.0\] – 2026-10-31

### Added

- Folder content list configurable (F48, user request): The folder preview with content list remains the mandatory default; the new toggle "Show folder contents in the preview" in the "General" section (default on, config key folder\_contents) shows the plain folder icon with file information when deselected (the behavior before 0.23.0). Toggling saves immediately and rebuilds a currently highlighted folder live; file previews remain untouched (→ REF PAN-FOLDER-2).

## \[0.32.0\] – 2026-10-31

### Added

- Text preview for "opaque" file types (F47, user finding): The type guesser reads only the NAME – index.theme counted as application/x-theme, .xsession-errors.old as application/x-trash ("backup"), both without text preview although their content is plain text; extensionless dotfiles such as .xsession-errors already came through the F23 sniffer to the preview. Now: (1) .theme/.old/.bak/.orig in the extension whitelist \_TEXT\_EXTRAS (.swp stays out, Vim swap is binary); (2) for opaque types (backup, theme, unknown/application/octet-stream) the sniffer decides on the content before the preview gives up – readable text is shown, binary files fall at the control-character threshold (→ REF PAN-F47-1).

## \[0.31.11\] – 2026-10-31

### Changed

- Folder list IX (F46 IX, user description): The 10/10/8/8 inner padding now sits INSIDE the slab – the margins hang on the row contents (10 px at the sides, 8 px on top of the first and below the last row) instead of as margins in front of the ListBox. The theme surface of the slab fills the viewport edge to edge; the black carrier of the list (parent level), which the user only saw with an overlong list, has no exposed area left. The scrollbar itself was already theme-colored (→ REF PAN-FOLDER-1, PAN-BG-2).

### Added

- Panel scan (F46 IX): The pixel probes additionally read a complete horizontal color profile at panel height – the log prints color runs compressed with a black-pixel counter and thus also shows stripes between which no fixed probe sits (→ REF PAN-BG-2).

## \[0.31.10\] – 2026-10-31

### Fixed

- Panel background VIII (F46 VIII, pixel probe finding): The probes from 0.31.9 caught the black exclusively at column 2 (pw-12) – in the strip between slab edge and scrollbar column, and only while the scrollbar is visible; viewport, scroll window and panel are painted everywhere. Cause: Overlay scrolling lets the bar float in its own GdkWindow above the viewport, whose unpainted parts stay black. The folder list therefore gets a classic inline bar (set\_overlay\_scrolling(False)); painters and CSS now bite reliably. The pixel probes stay in as verification (→ REF PAN-BG-2).
- SyntaxWarning in previewer\_panel.py fixed: The STAND line carried \_-escapes in the module docstring; Python warned "invalid escape sequence" on every start – identifiers there now stand without backslash.

## \[0.31.9\] – 2026-10-31

### Added

- Pixel probe diagnostics (F46 VII, user finding): 0.31.8 ran cleanly and dbg showed ALL surfaces painted – the scroll window now also resolves rgba(56,56,56,0.999) (previously transparent) – yet the black strip remained. The image contradicts the widget model; the new diagnostics \_dbg\_ pixels therefore reads real pixels at nine points after painting (edge, scrollbar column at two depths, slab edge, column top/bottom, panel edge, slab center, in front of the panel) and logs the colors as a "Panel pixels:" line – the log thus shows WHERE black really sits (→ REF PAN-BG-2).

## \[0.31.8\] – 2026-10-31

### Fixed

- Panel background VI (F46 VI, user finding): The black background of the folder preview first appeared with the borderless request from 0.31.4 – only without the 8-px outer margin did the scroll window's own transparent GdkWindow reach the slab edge. The folder branch therefore no longer zeroes the outer margin (the margin of \_render\_inner remains). In addition: The CSS rule now also covers the scroll window itself and the junction, the dbg marker of the background painter is per widget now (a single marker let the lines of the four widgets pendulate endlessly – log flood), and the CSS dbg line prints only on color change (→ REF PAN-BG-2, PAN-FOLDER-1).

## \[0.31.7\] – 2026-10-31

### Fixed

- Panel background V (F46 V, user finding): 0.31.6 proved in the dbg lines working painters and set margins (all four widgets paint with source=Panel; ListBox margins 10/10/8/8) – yet the black strip remained and the padding was visually missing. Cause suspicion: The draw painter runs before the widget's standard draw – theme surfaces (trough, viewport) cover it; and the margin strips of the list show the viewport background instead of the slab. The background color therefore now also sits as a CSS rule on viewport and scrollbars (class pvw-surface, application priority above the theme; the scrollbars are re-applied on realize), and dbg names the own color of each widget's context per widget – showing what the theme itself paints there (→ REF PAN-BG-2).
## \[0.31.6\] – 2026-10-31

### Fixed

- Panel background IV (F46 IV, user finding): The black scrollbar layer remained in 0.31.5 too – the painter therefore now additionally covers viewport and scrollbars (more own GdkWindows; the scrollbars are only created on realize and are hooked there). dbg "Panel background (widget):" now names per widget where painting happened and reads back the ListBox margins after realize – if theme CSS overrides the widget margins (suspicion regarding the vanished list padding), it shows in the log (→ REF PAN-BG-2).
- Repo cleanup (user finding): On the 0.31.5 push the entry had accidentally landed in the repo as previewer-py.py while previewer.py stayed at 0.31.4 – Nemo loaded two providers (WARNING flood). Cleanup: delete previewer-py.py in repo and extension folder, previewer.py carries the current version.

## \[0.31.5\] – 2026-10-31

### Fixed

- Panel background III (F46 III, user finding): The 0.31.4 approach painted nothing under WhiteSur – the toplevel style context resolves no background color there, and the scrollbar region lies in the scroll window's own GdkWindow which the panel painting never reaches; black edges thus remained as soon as the folder list scrolled (both modes, while Nemo's own list shows dark gray there). The background painter now runs as a chain – panel context, toplevel, content slab, otherwise a base derived from the foreground color – and additionally on the scroll window itself. dbg "Panel background:" names the source and all candidate colors, the folder diagnostics reveals whether the scroll window carries its own GdkWindow (→ REF PAN-BG-2). Side note: the accidentally duplicated 0.31.3 line in the panel module header is removed.

## \[0.31.4\] – 2026-10-31

### Fixed

- Panel background II (F46 II, user finding/request): The style class background alone was not enough – GtkBox paints no CSS background color. The panel therefore draws the themed background in the draw signal FIRST, under all children – with the style context of the Nemo toplevel, because the panel context under WhiteSur-Dark may carry no resolved background color. And the folder list fills the column without borders – the outer margin of the content area is zeroed for that, the padding (10/10/8/8 px) sits INSIDE the list window (user request).

## \[0.31.3\] – 2026-10-31

### Fixed

- Black areas around the folder list (F46 + F43 fix III, user finding): Dark/light mode screenshots brought clarity – the black was never the icon but the unpainted background of the preview column (above/below the list, scrollbar region); the panel now paints it itself (style class background). And the silhouette icons now take their foreground color from the docked panel instead of the freshly built list that is not yet in the window – in light mode they were white and invisible because of that.

## \[0.31.2\] – 2026-10-31

### Fixed

- Icon silhouettes (F43, user finding): The 0.31.1 diagnostics showed that the loading course consistently picks -symbolic names – but the WhiteSur theme itself delivers colored icons under those names (dark slabs in dark mode). The folder preview therefore repaints every chosen symbol as a monochrome silhouette in the list's foreground color: alpha channel (shape) stays, RGB goes uniformly to the text color – bright in dark mode, dark in light mode, no matter what the theme smuggles in under the -symbolic name.

## \[0.31.1\] – 2026-10-31

### Added

- Folder icons diagnostics (F43, user finding): The dark slabs reappeared even under the strict symbol loading course (0.30.1) – the folder preview therefore logs the mapping content type → chosen symbol per render as a dbg line "Folder icons:", so the log shows which theme symbol actually loads per type.

## \[0.31.0\] – 2026-10-31

### Added

- Step trace for all functions (F45, user request): A central sys.settrace hook (install\_step\_trace, installed in the entry) logs every call with arguments, every return and every exception across all eight modules – without touching a single existing function. Activation via the environment variable NEMO\_PREVIEWER\_TRACE when starting Nemo: 1/call logs calls, line additionally every executed line; without the variable no hook runs (zero overhead)

## \[0.30.1\] – 2026-10-31

### Fixed

- Folder preview: icons strictly symbolic (F43 fix, user finding): GTK secretly loaded the colored full icon when the icon theme lacked a -symbolic variant – in dark mode dark slabs with black rim showed, sometimes on folders, sometimes on file types without symbol variant (such as SVG, archives). The symbol candidates are now checked against Gtk.IconTheme.has\_icon; if the theme variant is missing, the generic symbols step in (folder-symbolic respectively text-x-generic-symbolic) – never the full icon

## \[0.30.0\] – 2026-10-31

### Changed

- Folder preview: icons follow the system theme (F43 polish II, user request): Symbolic icons instead of fixed symbols – bright in dark mode, dark in light mode. Folders stay ahead of files as before (F43), hidden entries only appear in the list if Nemo shows them (Ctrl+H, org.nemo.preferences show-hidden-files) – otherwise the header hint counts them out (K1)

## \[0.29.0\] – 2026-10-31

### Changed

- Folder preview with icons and padding (F43 polish, user request): Every entry is preceded by the type icon from the icon theme – folder symbol or Gio-guessed file symbol in menu size, with fallback – and the list carries the same padding as the text previews (10/10/8/8 px)
- INSTALL.md: Installation switched to git clone (user rework adopted): git in the required packages, own sections "Change directory and clone git" and "Create the needed directory …", combined line "All packages at once" with all packages in one go; three blemishes fixed along the way: cd continuation with && instead of backslash (produced broken bash), step numbering 1./2./3. instead of 2./3./4., heading extended by "directory"; log example in the Install section brought from 0.3.1 to 0.29.0
- INSTALL.md: gir1.2-gtksource-4 (syntax highlighting in the text preview, new since 0.28.0) added to the optional packages block – Mint 22 virtually always ships it via xed, Debian 13 carries the same name; plus the note that audio playback (autoaudiosink) needs the plugin set gstreamer1.0-plugins-good, which Mint/Cinnamon brings along and minimal Debian does not

## \[0.28.1\] – 2026-10-30

### Added

- Syntax highlighting as a setting (F44 follow-up, user request): Toggleable in the "Text files" section (key text\_syntax), default on – unchecked, source code files always show the plain text; the toggle applies to the running preview immediately

## \[0.28.0\] – 2026-10-30

### Added

- Syntax highlighting in the text preview (F44, user request): Source code files (.py, .sh, .c, .js, .json, .xml …) appear colored as in an editor – GtkSourceView (optional package gir1.2-gtksource-4, the same module as xed) guesses the language from the file name; without the binding or without a recognized language the preview stays unchanged. Dark GTK themes get a dark color scheme (oblivion), light ones the classic; line numbers (F24) remain margin drawing and are not copyable

## \[0.27.0\] – 2026-10-30

### Added

- Configurable document cap (F12 part 3, user request): In the new "Documents" section of the settings dialog choose whether PDF and office previews are capped (performance) or show all pages unlimited; the maximum page count is freely selectable (1–999, default 20 as before), changes apply immediately – also to the currently displayed document
- Page indicator above every document (F14, user request): Even single-page PDF and office documents show "Page 1 of 1"

### Changed

- Page indicator unified as "Page X of Y" (previously "Page X/Y")
## \[0.26.0\] – 2026-10-30

### Added

- LDIF address books and Windows contacts as contact cards (F7, user request): .ldif files (Thunderbird/Mozilla/Outlook exports, RFC 2849 with Base64 values and jpegPhoto) and .contact files (Windows XML, namespace-agnostic) render the same contact card as .vcf/.vcard

### Changed

- Contact cards without quantity limit (F7, user request): The 50-card cap is gone – all contacts of the file are built and shown scrollable; with a single contact no scrollbar appears

## \[0.25.1\] – 2026-10-30

### Changed

- Contact cards without card background (F7, user request): The card frame stays transparent – in dark mode a white tile hurts the eyes; shadow and hairline border remain
- More subtle corner radius (user request): Reduced by a third – contact cards like music covers (placeholder tile and cover frame with shadow) now round with 56/960 instead of 56/640 of the smaller edge

## \[0.25.0\] – 2026-10-30

### Changed

- vCard polish (F7, user request): Every contact card carries a rectangular frame with the corner radius of the embedded music covers (F34 formula) and the same drop shadow; files with several contacts now show ALL cards stacked, scrollable – no longer only the first (50-card cap with remainder hint)

## \[0.24.0\] – 2026-10-30

### Added

- vCard contact card (F7, part 1, user request): .vcf/.vcard files (vCard 2.1, 3.0, 4.0) appear as a real contact card – the contact photo circular (inline Base64 or local URI), without photo a circular placeholder; below name, position/company and the contact data (phone, e-mail, web, address, birthday) as a table. If the file contains several contacts, the first is shown; ICS (events as table) remains open

## \[0.23.0\] – 2026-10-30

### Added

- Folder preview as content list (F43, user request): Instead of the folder icon the panel shows the content – folders first (bold), then files with size, each alphabetically; hidden entries dimmed alongside, giant folders the first 300 rows with remainder hint

## \[0.22.0\] – 2026-10-30

### Added

- Preview toggle in Nemo's toolbar (F40, user request): Next to the view selector sits a button that shows and hides the preview sidebar – with CSD in the title bar, classically as a toggle right behind the view buttons of the Nemo toolbar; the icon is builder-view-right-pane-symbolic (icon helper with theme fallbacks), and the state stays in sync via Ctrl+Alt+P
- Photo information for RAW files (F42, user request): NEF, CR2, CR3, ARW, ORF, DNG & Co. usually cannot be decoded by Gdk-Pixbuf – the panel now shows the photo table (camera, date, aperture & Co.) below the icon view when EXIF sits in the buffer
- Old MS Office formats in the preview (F39, user request): Binary .doc, .xls and .ppt files as well as RTF files run through the LibreOffice background conversion into sharp PDF like the OOXML formats; since they are no ZIP archives there is no embedded thumbnail – the transitional view shows hints about conversion, missing LibreOffice or failed conversion
- "Location" and custom fields in the image info table (F38, user request): If present, the table shows the XMP "location" (IPTC Core, right after the shooting location) as well as arbitrary XMP fields from non-standardized namespaces ("prefix:name") – parsed with Python built-ins in the worker thread, at most ten extra rows, each only with an existing value

### Changed

- Image preview in a 60/40 split (F38, user request): The column splits into a 60 % area for the image (centered vertically and horizontally, across the full column width) and a 40 % area for the image information; the EXIF/size table (F36) runs in there, the split survives window resizing via a live follow-up. SVG previews use the same split, their size row sits in the info area
- New icon for the open button (F40, user request): Opening the file in the default application now carries the pencil icon (document-edit), no longer the document-open icon; if it is missing in the icon theme, the previous name steps in as fallback

### Removed

- Hide button in the panel header (F40, user request): The toggle has moved into Nemo's toolbar as the preview toggle (see Added) – Ctrl+Alt+P keeps working unchanged

### Fixed

- Photo information from HEIC/HEIF (F41/F42, user report): The EXIF sits there as an "Exif" item in the middle of the container – sometimes with, sometimes without APP1 prefix, sometimes only at the end of the file. An accidental early "Exif" hit in the meta box aborted the old single search; the parser now collects validated candidates across the whole buffer and takes the first with EXIF
- Broken office files show an icon (K2): Instead of a bare hint line the generic icon view sits as a visual anchor above the error message
- SVG preview via the Cairo route (K3): Intrinsically small SVGs now fill the panel width (DPI rendering, vector stays sharp), and the call uses the current librsvg API instead of the deprecated get\_pixbuf(); without pycairo or with an old librsvg the previous path steps in as fallback
## \[0.21.0\] – 2026-10-30

### Added

- Photo info table with EXIF data (F36, user request): Below image previews sits a table with height, width, shooting date, shooting location (GPS in decimal degrees), camera model, exposure time, focal length with 35-mm equivalent, aperture and ISO – each row only if the value exists; height/width follow the EXIF rotation. The EXIF parser runs with Python built-ins in the worker thread (no new dependency); vendor differences are caught by standard fallbacks: exposure time/aperture from APEX values if needed, date as a cascade original → digitized → file, camera model without vendor duplication. The previous size label has been absorbed into the table

## \[0.20.0\] – 2026-10-29

### Added

- Genre in the music preview (F35, user request): The Discoverer reads the genre tag along; the row appears only if the tag exists

### Changed

- Cover shadow re-aligned (F35, user request): The drop shadow of the covers now sits right and bottom, extends 3 px further there and is more transparent overall (4 % opacity per step instead of 5.5 %)
- Music info rearranged (F35, user request): The year no longer sits in the album row but as its own row below – label "First released"
- Colons (F35, user request): All labels of the info tables (music, video, EML, e-book, font) end with a colon – set centrally in the table helper
- Header thinned out (F35, user request): Icon, file name, type, size and modification date are removed from the header area of the preview column – Nemo's list shows all of that already. What remains are the open and hide buttons; the hint "(file not found)" now sits in the content area

## \[0.19.0\] – 2026-10-29

### Added

- Cover frame in the music preview (F34, user request): Embedded covers get the same rounded corners as the placeholder tile (56/640 of the edge length – the radius scales with the display), and every cover – embedded or placeholder – carries a small drop shadow. The shadow is built stacked in Cairo from six semi-transparent tiles, without blur filter; without PangoCairo the cover stays unframed. Video tiles and image previews are untouched

## \[0.18.0\] – 2026-10-29

### Added

- Extended music information (F33, user request): The audio preview now determines title, artist, duration, track number ("x of y"), album with year, album artist, disc number ("x of y") and codec and shows each row only if available. For the year the original release wins (original-date), otherwise the date tag is read as year. Peculiarities of the tag formats are caught defensively: ID3 (MP3) and MP4 report track/disc numbers as number pairs, Vorbis comments (FLAC, Ogg) partly as string "n/m" – both are understood; the codec comes from the audio codec tag, if needed from the container format

### Changed

- Audio preview rearranged: The playback bar (play/pause, slider, position) sits with some distance UNDER the cover, the information follows below. The previous file row is gone – Nemo shows the file name right next door anyway

## \[0.17.0\] – 2026-10-29

### Changed

- Image preview with height cap (F32, construction stage 1, user request): Image previews – raster images as well as SVG – fill at most 60 % of the column height. The display height couples live to the current column height: On window resize the live scaling pulls the cap along (new height tracking in size-allocate plus \_preview\_height). The image is no longer packed expanded; the container holds exactly the (capped) image height via keep\_height. Directly below the image sits a horizontal separator with 8 px distance top and bottom – the area below is reserved for additional image information and stays empty for now; the existing size label ("W × H px") now sits below the separator. Embedded images (audio covers, office thumbnails, video frames) and all other previews are untouched. Implemented in the media renderer with the new pack helper \_pack\_image\_capped; the \_scaled\_image extension by frac\_h sits in the panel core and is thus available to all renderers
## \[0.16.3\] – 2026-10-29

### Changed

- F24 look (user request "for better distinguishability"): The line numbers now appear slightly darker and smaller. Opacity rises from 60 % to 75 % of the theme text color – on light ground the numbers were too washed out –, and the number font scales to 80 % of the text font size (with a floor at 1 pt so tiny sizes do not slip to 0). The same scaled probe measures the margin width so margin and number font match; copy behavior and all other F24 properties (margin drawing outside the buffer, only visible lines, live toggle) remain unchanged

## \[0.16.2\] – 2026-10-28

### Fixed

- F24 field fix 2, first finding (test field 0.16.1): The space for the line numbers was there, but the numbers stayed invisible. "draw" is a RUN\_LAST signal – the handler registered via connect() ran BEFORE the TextView standard drawing, which afterwards fills the background and paints over the margin. The handler is now registered via connect\_after() and draws ON TOP of the standard drawing (classic overlay order)
- F24 field fix 2, second finding: Deactivated line numbers in the settings took effect immediately (the text moved up), but re-activating did nothing. The marker \_last\_textish stored the linenumbers toggle instead of "current preview is TextView-based" – after deactivating it sat at False, so the toggle did not re-render on re-activation. The marker now marks TextView-based previews in general; the toggle thus works live in both directions. Expensive renderers (PDF, office, audio, video, image, folder) remain untouched as before
- Hardening: If the line number drawing ever fails (future Nemo/GTK changes), the draw handler now reports the error once via dbg instead of silently – draw fires often, a closure flag prevents log spam

## \[0.16.1\] – 2026-10-28

### Fixed

- F24 field fix (test field 0.16.0): The line number margin crashed with an AttributeError on the first click onto a text file – the GI binding of Pango.Layout does not offer get\_pixel\_width(). The margin width measurement now uses get\_pixel\_size(); the fallback onto the generic tile had caught the crash, but the text preview itself stayed empty. With the fix the line numbers appear as intended in 0.16.0

## \[0.16.0\] – 2026-10-28

### Added

- Line numbers in the plain text preview (F24, user request): Text files and extensionless text files show their line numbers in the left margin. The numbers are a margin drawing OUTSIDE the text buffer – selection and copy (Ctrl+C) capture only the text itself, the numbers are never copied along. Wrapped lines keep their number on the first visual line; only the visible lines are drawn
- New "Text files" section in the settings dialog: CheckButton "Show line numbers (not copyable)" – active by default, saved immediately (key text\_line\_numbers in the conf) and applied live to the currently shown text preview. Only plain text previews are rebuilt on toggling; markdown, e-mail, e-book and font waterfall stay without numbers and untouched
- Deliberately built without GtkSourceView (no new package): The numbers are drawn in the draw handler of the existing TextView

## \[0.15.0\] – 2026-10-28

### Changed

- Structure release (F28/F29/F31): The extension consists of eight modules – the panel core (previewer\_panel.py) remains the heart, but the renderers for media (previewer\_render\_media.py), documents (previewer\_render\_docs.py) and text (previewer\_render\_text.py) are outsourced as mixin classes, likewise the toolbar including the settings dialog (previewer\_toolbar.py). Two shared base helpers (\_pixbuf\_from\_bytes, \_zf\_read\_capped) now live in previewer\_util.py, where they are available to all renderers
- The entry (previewer.py) now checks at load time that all eight modules carry the identical PREVIEWER\_VERSION – if an old copy sits in the extension folder, the terminal warns immediately
- F29: The toolbar is – as the user asked, "considered useful: implemented" – its own mixin module; the action bar, the settings dialog (F12) and the shortcut Ctrl+Alt+P behave unchanged
- F28: Long comment and history blocks are moved out of the code into the new REFERENZ.md; the code carries markers of the form `# → REF PAN-R9-1` (module prefix + topic + number) in their place. REFERENZ.md is a living project document in the repository and is deliberately NOT deployed – the deployment copies only the \*.py files
- Behavior unchanged: There are no new features and no bug fix – all renderers, caps (0.9.2), thread disciplines (R1/B7) and settings (F12) work exactly as in 0.14.1

## \[0.14.1\] – 2026-10-28

### Fixed

- Markdown tables were as wide as their longest cell and then fell apart into wild wrapping in the TextView (field test 0.14.0 with the schedule table of planned.md): Tables now keep an overall budget in display columns – laid out for the 300-px default panel –, narrow columns keep their full width, and overlong cells wrap multi-line INSIDE their column, as in the browser. The columns stay flush, header and gray separator line run across all lines of the logical table row. Cell markup spanning a cell wrap is deliberately not glued together – valid markup wins, the raw text fallback must never kick in because of a table
- Emoji width: 🔴 ✅ ☑ and similar symbols occupy two display columns in the TextView – the width measurement of the tables now counts them twice (and the variation selector FE0F not at all), otherwise emoji cells visibly stuck out
- Backslash escapes per CommonMark (\[ becomes \[) – 0.14.0 showed them as raw text, e.g. in headings like $$ 0.14.0 $$
- Masked bars in tables: `\\|` is a literal bar in GFM, not a column separator

## \[0.14.0\] – 2026-10-28

### Changed

- Markdown preview much more browser-like (K4): The converter now covers the widespread markdown variants (GitHub Flavored) instead of only the standard core. New: GFM tables (bold header, gray separator line with box characters, columns flush in monospace, right alignment with `---:`), task lists (`[x]`/`[ ]` become ☑/☐, checked items appear struck through as in the browser), ordered lists (1./1)), indented and nested lists with level characters (•/◦/▪), Setext headings (`===`/`---` below the line), bold+italic (`***…***`), `~~strikethrough~~`, multiply nested quotes (`> >`), autolinks in angle brackets, separator lines also with spaces (`- - -`) and links with parentheses in the URL (previously broke the regex). Headings of levels 1 and 2 get an underline (approximates the colored bar of the browser rendering), and headings, rules and tables get air above – documents like planned.md or changelog.md thus appear as structured as in the browser. Deliberately unchanged: no webview, no new package dependencies; wide tables wrap in the panel instead of scrolling horizontally; 4-space code blocks stay unconsidered (collides with list indentation). The existing safety line remains: invalid markup leads to the dbg message and to showing the raw text
## \[0.13.0\] – 2026-10-28

### Added

- Setting "Default width at startup" (F12, part 2): Under "General" in the settings dialog the width can be set with which the preview column opens after Nemo starts. The SpinButton carries the CURRENT value in advance (at least 260 px, the smallest allowed value); next to it a subtle line names the default (300 px) and marks the actual state as "current". If the user drags the preview column at the divider, the chosen width automatically becomes the future start width: it lands – debounced, only once the divider stands still – in the configuration file and is applied exactly like that on the next start. Changes in the settings dialog apply immediately: the panel pulls to the new width live, without saving or restarting. If the settings dialog is open while the divider is dragged, the SpinButton follows along (unless the user is typing in it right then)

### Changed

- Default start width of the panel changed from 340 px to 300 px (user request); without a configuration file 300 px now applies

## \[0.12.1\] – 2026-10-28

### Fixed

- Settings were not saved (B8, reported from the test field): 0.12.0 accessed Gio.Keyfile for the configuration file – but PyGObject binds GKeyFile as GLib.KeyFile (GKeyFile is a GLib class, not a Gio class). The error was caught by the defensive blocks ("configuration not saveable" in the terminal log), the settings dialog stayed usable, only the persistence was ineffective. The file now runs via GLib.KeyFile with a compatibility resolution for the old alias GLib.Keyfile (same pattern as with the Discoverer in the media preview); if the class is missing in the binding, the panel reports it via dbg and stays on the defaults instead of failing silently

## \[0.12.0\] – 2026-10-28

### Added

- Settings dialog (F12, part 1): The gear button of the toolbar now opens the configuration window "Nemo Previewer – Settings" – ALL settings of the preview column will gather here. First working setting: "Show preview column at startup" (unchecked, the column stays invisible after Nemo starts; Ctrl+Alt+P shows it again at any time). Every change is saved immediately to \\~/.config/nemo-previewer/nemo-previewer.conf (GLib-native INI format via Gio.Keyfile, no new dependency, directory created if needed) and applied on every start of Nemo – the entry applies the configuration only AFTER showing the panel, otherwise a requested invisibility would be overridden immediately. Broken or half-written configurations fall back to the defaults silently and never keep Nemo from starting. A repeated gear click brings the existing window to the front instead of opening a second one

### Changed

- Preview toolbar \\~5 px slimmer (user request): The inner padding top/bottom of the ActionBar sits at 3+4 px, below the Adwaita default of 6+6 px; if a theme cannot apply the rule, it stays with the theme default without error

## \[0.11.0\] – 2026-10-28

### Added

- Preview toolbar (F19, part 1): At the bottom edge of the preview column a static toolbar (Gtk.ActionBar) with its own separator line above the content area now runs – always visible while the panel is active (user decision: no show/hide per renderer; the renderer actions F13/F20/F21/F24–F27 will register here later). On the far right sits a fixed settings button with a gear from the system icons (preferences-system-symbolic, tooltip "Settings"); in the first construction stage deliberately without function – the configuration (F12) will dock there; until then the button only acknowledges clicks in the terminal log

## \[0.10.4\] – 2026-10-28

### Fixed

- Image preview still did not appear even after the R9 fix 0.10.3 (B7, second part): The image widgets packed in the idle callback lie temporally AFTER the show\_all() of the render pass and were therefore never shown – GTK3 does not display unshown widgets. The R1 media preview therefore carries an explicit own show\_all at the end of \_media\_probe\_done (with comment); exactly this had been overlooked in the R9 image rework of 0.10.2. The image callback now shows its result on both exit paths (preview AND error fallback) with its own show\_all. The "Loading image" note that previously stayed forever is thus truly replaced for the first time. Also new are dbg diagnostics lines so the terminal log can now trace the image path: "Image read … (bytes)", "Image decoded … (dimensions)" and "Image result discarded, selection moved on …" on fast clicking through

## \[0.10.3\] – 2026-10-28

### Fixed

- R9 regression from 0.10.2 (B7): In the field test no image previews appeared at all. Cause: 0.10.2 decoded the images in the background thread and thereby created Gdk objects (PixbufLoader) outside the GTK thread – against the proven R1 pattern of the media preview ("no Gdk objects in the worker"); the worker failed silently, without traceback or error hint, and the "Loading image" note stayed. The background thread now only reads the file (pure Python I/O); decoding, EXIF rotation and scaling run back in the GTK thread – the same discipline as with the media covers. The unnecessary GI warm-up for the image decoding (it created a PixbufLoader that nobody closed – source of the GdkPixbuf warning "finalized without calling gdk\_pixbuf\_loader\_close()" in the terminal log) is gone completely. All acceleration levers from 0.10.2 remain: "Loading image" hint immediately, decode cap max(2 × panel width, 1024), original dimensions in the info label, stale discard on fast clicking through
## \[0.10.2\] – 2026-10-27

### Changed

- Image preview accelerated (R9 from planned.md): Large images (typically 20-MB JPEGs with 50–100 megapixels) previously blocked the whole UI because reading, decoding and EXIF rotation ran synchronously in the GTK main loop. Two-stage as with the media preview: a "Loading image" hint appears immediately, the decoding runs in a background thread, and the finished pixbuf is handed into the panel via idle callback (silently discarded if the selection moved on). Additionally the size-prepared cap decodes to max(2 × panel width, 1024) instead of stubbornly at 4096 px – decoding becomes many times cheaper, the live scaling at divider dragging loses nothing. The info label now shows the ORIGINAL dimensions from the file header instead of the capped decode size. The bomb protection from 0.9.2 remains fully intact; if the thread path ever fails, the previous synchronous path steps in as a lifeline

## \[0.10.1\] – 2026-10-27

### Fixed

- Markdown preview (B6): The body was overridden with a hardcoded default font at 9 pt via override\_font and thus appeared smaller than the rest of the interface – the text preview (monospace) in contrast acts like the system font size. The markdown preview no longer overrides the font at all and uses the system font of the GTK theme (i.e. the system's font size); headings scale along since their size specs are relative to the base font. EML and e-book preview stay at 9 pt for now

## \[0.10.0\] – 2026-10-27

### Added

- Text preview for extensionless files (F23 from planned.md): Freely named files (e.g. notes, todo, dotfiles like .bashrc) landed on application/octet-stream via the MIME type guesser and showed only icon and file info. Files without extension are now checked by content sniffing: the first 4 KB must contain no NULL bytes and at most 5 % control characters – only then does the dispatcher show the normal text preview. Extensionless binary files (executables, core dumps) stay with the generic view; the usual caps of the text preview (256 KB / 2000 lines) apply unchanged

## \[0.9.2\] – 2026-10-27

Hardening package from the second security audit (focus buffer overflow/OOM): Classic overflows are ruled out at the Python level; a doctored image, PDF, EPUB, DOCX or EML could however shoot Nemo down via giant allocations. No new functions, normal files behave unchanged.

### Fixed

- Image preview: GdkPixbuf decoded the FULL resolution before the cap kicked in – a PNG declaring only 30000×30000 in its header allocated \\~3.6 GB (OOM crash). `_pixbuf_from_bytes` now uses the size-prepared cap (shrink at decode time) and is now also the primary route of the image preview (raw data cap 64 MB, fallback `new_from_file_at_scale`)
- PDF preview: The lower scale clamp (0.2) forced rendering at 20000×20000 px ≈ 1.6 GB per page for pathologically giant pages (\\~100000 pt) – an additional pixel budget (4096²) per page now applies, recalculating area-true only in the extreme case
- EML preview: The parser read the ENTIRE file – multi-GB .eml ate Nemo's memory; only the first 2 MB are read now (headers sit at the top anyway)
- EPUB preview: `META-INF/container.xml` and the OPF file were read uncapped (decompression bomb gap next to the existing R4 caps for chapters and covers) – both now via `_zf_read_capped`
- Office preview: Embedded thumbnail (16-MB cap) and content.xml/word/document.xml (2-MB cap) are no longer read uncapped; media covers from tags with a 32-MB byte cap

### Changed

- Selection detection (previewer\_select.py): Wildcall protection – the function pointers read via the computed vtable offset (peek\_selection, get\_name, get\_uri) are checked against the executable address ranges of the Nemo libraries before the call (`/proc/self/maps`); a Nemo update with a shifted class layout thus leads to a cleanly disabled route instead of a wildcall that would kill Nemo

## \[0.9.1\] – 2026-10-27

Security and redundancy audit across all four modules; no new functions, preview behavior unchanged.

### Fixed

- Crowbar race in the entry (previewer.py): An outdated location widget crowbar could still be placed after a folder change and overwrite the current folder path with the old path; the path is now set exclusively synchronously in `get_widget`
- Poll timer leak in the entry (previewer.py): The 500-ms safety timer kept running as a zombie after the Nemo window closed; it is now cleaned up on the window's "destroy" signal
- Office conversion after panel teardown (previewer\_panel.py): The child watch on the LibreOffice conversion could still hit the already dismantled panel; the result is now discarded and only the temp folder cleaned up

### Changed

- Redundancy cleanup (previewer\_panel.py, behavior unchanged): The TextView building (previously five times identical: text, markdown, EML body, e-book, office text excerpt), the capped text file reading (text + markdown) and the info table (previously inline in the EML header, audio and video next to `_meta_grid`) now use the shared helpers `_text_view`, `_read_text_file` and `_meta_grid`
- Redundancy cleanup (previewer\_select.py, behavior unchanged): The vtable loop and the TreeView fallback now read the file name via the shared helper `_iface_file_ name`; the basename from a URI via `_name_from_uri` (previously each implemented identically several times)
- Entry module header updated: Video shows a tile with an open button since 0.7.0/0.8.0 (no longer "first frame as still image") and Poppler renders all pages scrollable (no longer "the first page sharp")

## \[0.9.0\] – 2026-10-27

### Added

- PDF preview: Page indicator "Page X/Y" above the scrollable area (F14 from planned.md) – while scrolling it counts up to the page whose bottom edge crosses the top edge of the viewport, i.e. the page you are over. Single-page PDFs show no indicator; for multi-page PDFs with more than MAX\_PDF\_PAGES pages the existing hint "First X of Y pages" remains in addition

### Changed

- PDF preview: The hint "N pages – scroll down for the preview." is gone – the new page indicator conveys the number by now

## \[0.8.0\] – 2026-10-27

### Removed

- Video playback in the panel (0.7.0–0.7.2): Fully dismantled. In the test field the picture could not be bound stably into the preview column – without the package gstreamer1.0-gtk3 gtksink is missing (the playbin then opened its own window), and the custom appsink build showed no picture in the field despite window and redraw fixes (0.7.1, 0.7.2). The video preview shows the generic tile as before (dark petrol gradient, play triangle, film perforation) along with the file information; playback runs via the open button in the media program of choice. The player bar remains exclusively for music, the central building blocks (\_playbin\_set\_uri/\_player\_bar) remain preserved for a later retry

## \[0.7.2\] – 2026-10-27

### Fixed

- Video preview (custom sink output): Sound ran but the picture stayed at the placeholder tile – the DrawingArea was never prompted to redraw after its first (empty) draw. The frame timer now explicitly calls the redraw (queue\_draw) after each pulled frame

## \[0.7.1\] – 2026-10-27

### Fixed

- Video preview: The playback picture appeared in its OWN window instead of the preview column when gtksink was missing (package gstreamer1.0-gtk3) – the playbin falls back to its default video sink in that case, which opens a window on its own. The video output is now three-stage: gtksink if installed; otherwise an own DrawingArea that draws the frames into the preview column itself via an appsink (videoconvert, raw frames in RGBA, approx. 30 fps) – without an extra package, on X11 as on Wayland; only if both are impossible does playback run with sound only (fakesink). A separate window never opens again

## \[0.7.0\] – 2026-10-27

### Added

- Video preview (F22, conclusion): Files without an embedded thumbnail now show a generic tile as with music – dark petrol gradient, semi-transparent play triangle and film perforation at the top and bottom edge, drawn at double resolution (HiDPI-sharp); if PangoCairo is missing, a video-x-generic icon fallback applies
- Video preview (F22, conclusion): Videos are playable in the panel – the playbin puts its picture output into a gtksink widget that appears below the tile; the player bar (play/pause, slider, position) is shared with the music preview. If gtksink is missing (package gstreamer1.0-gtk3), playback runs with sound only, with a hint
- planned.md: Working file with weakness analysis (as of 0.4.1) and feature proposals including solution sketches, effort estimates and recommended order of processing
- planned.md: F19–F22 added (preview toolbar at the bottom edge, OCR button for PDFs, office→PDF button, video placeholder image and playback in the panel) including roadmap extension

### Changed

- INSTALL.md: Debian 13 notes added – there is no package "python-gi" there (the Python 3 bindings are called python3-gi and are pulled in by nemo-python, which Cinnamon does not preinstall on Debian); SVG package name unified to gir1.2-rsvg-2.0 (valid on Mint and Debian); tested on Debian 13 (Trixie)

### Removed

- Video preview: the still image extraction from the video track introduced in 0.6.0 (playbin + videoconvert ! jpegenc ! appsink in the worker thread) is removed again – in practice it produced no picture, and touching the Gst.PlayFlags missing in the Mint 22 binding crashed the GI warm-up (and with it every video preview) with an AttributeError. Embedded preview images from the tags keep showing if present
## \[0.6.0\] – 2026-10-27

### Added

- Video preview: Still images are now extracted from the video track itself if the file carries no embedded thumbnail in the tags – which is almost always the case for series and movie files (the previous route via TAG\_PREVIEW\_IMAGE therefore practically never produced a result, visible after the Discoverer fix in 0.5.0). A playbin with a videoconvert ! jpegenc ! appsink chain is put into the PAUSED state in the probing background thread; after the preroll exactly one JPEG flows back as bytes and is decoded in the GTK thread – the UI does not block (max. 8 s wait, then the hint applies). Requirement: gstreamer1.0-plugins-good (jpegenc); audio is discarded, only the video track is decoded. F22 from planned.md, part 1 (placeholder tile and playback in the panel follow later)

## \[0.5.1\] – 2026-10-27

### Changed

- Folder preview (K1, deliberately solved as a compromise): Hidden entries keep being counted but are now reported transparently – the hint reads "The folder contains X files, X of them hidden" (singular for one entry; without hidden entries the addition is omitted, for empty or unreadable folders "The folder is empty." respectively "Folder" appears). Previously "Folder with X entries" concealed whether hidden files are contained – the number then also did not match the visible stock in the file manager

## \[0.5.0\] – 2026-10-27

### Added

- Audio preview: Even without an embedded cover a placeholder tile now appears above the media controls – diagonal color gradient (dark blue-gray to dark violet) with a semi-transparent music note symbol and rounded corners, drawn in Cairo/Pango at double resolution (HiDPI-sharp); if PangoCairo is missing, an icon fallback on dark ground applies. Files with and without cover thus show a uniform appearance (pulled forward from planned.md, listed there as F18)

### Fixed

- Audio/video: Tags, duration and covers never appeared – not even in earlier versions. The cause was a binding error in the source code since the first audio preview: The synchronous probing is called discover\_uri() in the Python binding (C name gst\_discoverer\_discover\_uri, WITHOUT "\_sync"); a discover\_uri\_sync does not exist, the AttributeError was silently swallowed. The new placeholder cover made the old error visible for the first time. The probing now calls the correct name; additionally the involved GI classes are warmed up once in the GTK thread (PyGObject resolves method tables lazily) and the probing runs in the worker as a fully resolved callable

## \[0.4.3\] – 2026-10-27

### Changed — Robustness package from planned.md (R1–R8)

- R1: The media probing for audio/video (GStreamer Discoverer) blocked the GTK main loop – for slowly reachable media (USB, network drive) the window froze for up to 10 seconds. It now runs in a background thread; the panel immediately shows a "Reading media information" hint and stays operable, the result swings back into the main loop via idle
- R2: PDF preview: Page 1 renders immediately, the remaining pages (up to MAX\_PDF\_PAGES) are pushed in one per idle pass – even large or scanned PDFs stand in the panel instantly
- R3: Scaling design trap fixed: The live scaling with the panel width knew only ONE image per preview (single slot) – every additional scaled image (e.g. cover plus embedded images) would have overwritten the first. The scaling parameters now sit as Python data per image in a list; any number of images scale along
- R4: EPUB read caps against decompression bombs: chapter documents are read with a 2-MB cap, covers with a 16-MB cap – a tiny, hugely inflated XHTML inside the EPUB can no longer block the panel for seconds
- R6: EPUB3 navigation files (properties="nav") are skipped when collecting text – previously the table of contents could show up as the "text beginning"
- R7 (limited): MOBI record boundaries are cleaned – half-torn multibyte sequences and trailing entry remnants at the record edge produced visible character garbage between paragraphs. Deliberately NOT implemented: the full backward decoding of the trailer sizes; without reference material a decoding error would be worse than the cosmetic flaw (see planned.md)
- R5: The font temp folder (\\~/.local/share/nemo-python … process temp) grew unbounded – every viewed font was held on disk until the process ended. The folder is now capped at 64 copies; fontconfig keeps removed fonts in memory, already seen waterfalls stay correct

### Watch item (no code fix)

- R8: The selection detection accesses internal Nemo structures (class vtable offsets). After Nemo updates check the log: If all four modules report their version and "Selection changed …" lines appear, all is well; the fallback cascade (vtable → GI → ATK) catches deviations. Kept under observation in planned.md permanently

## \[0.4.2\] – 2026-10-27

### Fixed — Bug package from planned.md (B1–B5)

- B1: Two fonts with the same file name from different folders overwrote each other at the fontconfig pickup – the target name now contains a hash of the source path, the waterfall always shows the selected file
- B2: The audio player did not know its track end (no bus watch): after the end the pause icon stayed and the position froze; the display now jumps back to 0:00, and playback errors appear as a hint in the panel instead of staying invisible
- B3: The position timer ran forever (even after window teardown) and was never cleaned up – it now runs only during playback and is cleanly removed on switching, stopping and teardown
- B4: If the office cache was unwritable (disk full, \\~/.cache read-only), LibreOffice converted again on every selection – the document is now marked as failed and the finished PDF is shown directly from the temp folder (not thrown away)
- B5: MOBI files were read fully into memory – a 500-MB AZW3 could freeze Nemo; only the head up to 8 MB is read, the text records sit at the file start anyway

## \[0.4.1\] – 2026-10-27

### Fixed

- Font waterfall showed the fallback font instead of the actual family: GTK's default Pango font map is built at startup and misses fonts added later via fontconfig. The waterfall is now pre-rendered with its own fresh font map into a pixbuf (text color from the theme, pre-rendered at double size and scaled down live with the panel width).

### Changed

- Largest waterfall size reduced from 48 pt to 36 pt

## \[0.4.0\] – 2026-10-27

### Added

- Font preview as waterfall (.ttf, .otf, .ttc): The file is pulled into fontconfig only for the running process (FcConfigAppFontAddDir via ctypes – nothing is installed), the family and style name is read directly from the sfnt name table, and a sample text shows the font at sizes 8 to 48 pt. If Pango cannot find the family, a hint appears and the waterfall runs with the fallback font. No new package dependencies.

## \[0.3.1\] – 2026-10-27

### Changed

- Installation guide as its own file INSTALL.md (English) in the repository: requirements, optional packages per preview type, installation, upgrade, uninstallation and troubleshooting. The corresponding installation and uninstall passages were removed from the module docstrings; they now refer to INSTALL.md.

## \[0.3.0\] – 2026-10-26

### Added

- E-book preview (Python built-ins only, no new packages):
  - EPUB (.epub): title, author and language from the OPF content file, embedded cover (manifest reference or heuristic) and the text beginning in reading order (spine)
  - FictionBook 2 (.fb2): title and author, cover from the embedded base64 resource, text beginning of the main body
  - MOBI (.mobi, .prc, .azw, .azw3): title, author from the EXTH header and text beginning; PalmDoc decompression in pure Python; files with HUFF/CDIC compression are rejected with a hint
  - unreadable/broken e-books show a hint instead of an empty preview
- New constant MAX\_EBOOK\_CHARS (30 000 characters text beginning per book)

## \[0.2.2\] – 2026-10-26

### Fixed

- SVG files were not shown (GdkPixbuf error "format could not be recognized"): GdkPixbuf ships no SVG loader anymore since version 2.42. SVGs are now rendered via librsvg if present (package gir1.2-rsvg); otherwise a hint appears instead of an error message. Non-loading raster images also now show a hint instead of an empty preview.
- The office cache was never written: os.replace fails silently with "Invalid link across device boundaries" (EXDEV) when /tmp is a tmpfs on its own device. Because of that LibreOffice converted the same document again on every selection. The cache now uses shutil.move, which copies across devices – every conversion runs only once per document version.

## \[0.2.1\] – 2026-10-26

### Fixed

- Markdown preview stayed empty for files with `---` lines (YAML front matter, separators): an operator precedence error produced invalid Pango markup tags that GTK silently discarded on insert. Fixed; additionally the markup is validated before insertion – in doubt the raw text now appears instead of an empty preview.

## \[0.2.0\] – 2026-10-26

### Added

- Markdown preview (.md) rendered: headings, bold/italic, inline and block code, lists, quotes, separators and links as formatted text (Pango markup, without new package dependencies)
- EML preview (.eml): headers (subject, from, to, cc, date) as a table plus body – preferring text/plain, otherwise the HTML part is cleaned into readable text (Python built-ins)

### Fixed

- EXIF orientation of images is now always applied: photos that carry the rotation only in the orientation tag were previously shown sideways or in the wrong format; the pixel dimensions below the preview now show the orientation actually displayed

## \[0.1.0\] – 2026-10-26

First versioned release of the Nemo extension "Previewer".

### Added

- Docked preview panel on the right in the Nemo window (crowbar technique via Nemo.LocationWidgetProvider and Gtk.Paned), divider freely draggable
- Previews: images, text/source code, PDF (all pages scrollable, up to 20 pages), audio (GStreamer player with play/pause, position slider and seek), video (still image, tags, duration), folders and file information for everything else
- Office documents sharp: LibreOffice conversion in the background to PDF, cached in \\~/.cache/previewer; during the conversion the embedded thumbnail with hint, the sharp result appears automatically; without LibreOffice the thumbnail from the document ZIP
- Selection detection via NemoView.peek\_selection (class vtable), the Nemo selection API, Gtk.IconView/TreeView and ATK fallbacks; selection signals are discovered and connected at runtime
- Live scaling of the preview with the panel width without re-rendering
- Panel show/hide via Ctrl+Alt+P
- Four-module structure (previewer.py, previewer\_panel.py, previewer\_select.py, previewer\_util.py) with version check at startup: outdated files in the extension folder become visible in the terminal log immediately as a WARNING message
- changelog.md and semantic versioning from 0.1.0

### Fixed

- Audio position slider did not move along during playback: With unknown track length (Discoverer failed) the slider range was only 0–1 and the timer could never move it; the range is now pulled from the real playback length, and while the user drags the slider the timer no longer pushes it away
- GstPbutils.Discoverer constructor invalid on newer PyGObject builds (now Discoverer.new with fallback) – title/artist/album, track length and cover now appear for audio and video