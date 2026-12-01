# Yezhi Translate · Web & PDF Translation

[简体中文](README.md) · [User guide](https://cherubr.github.io/yezhiyi-public/help/en.html) · [Change log](https://github.com/cherubr/yezhiyi-public/blob/main/CHANGELOG.md) · [Report an issue](https://github.com/cherubr/yezhiyi-public/issues)

Yezhi Translate is a Chrome extension that displays translations below webpage text and provides a dedicated PDF reader with OCR, revisions, editing, and export. It supports bilingual reading of webpages, technical material, and PDF documents.

The current source version is **1.0.6**. The installable Chrome Web Store version depends on its release status.

[Install](#install) · [Quick start](#quick-start) · [Webpages](#webpages) · [PDF reading and export](#pdf-reading-and-export) · [Translation services](#translation-services) · [Personalization](#personalization) · [Privacy and security](#privacy-and-security) · [Known limitations](#known-limitations)

## Highlights

- **Bilingual webpages**: translate pages, selections, and individual paragraphs, including dynamic content, open Shadow DOM, and accessible iframes.
- **PDF tools**: a dedicated reader, local OCR, in-place revisions, independent editor drafts, and preserved-layout or structured-reading export.
- **Your choice of service**: use translation services, cloud AI providers, or a compatible local endpoint, with prompts and glossary rules.
- **Reading preferences**: five interface languages, sixteen themes with light and dark variants, and separate translation typography settings.

## Install

Use the store entry or installation file provided by the maintainer. The public documentation repository contains neither extension source nor an installation package and cannot be loaded as an extension.

If you have an installation package or project source:

1. Extract the package to a separate directory, or use your existing source directory.
2. Open `chrome://extensions` and enable **Developer mode**.
3. Choose **Load unpacked** and select the directory containing `manifest.json`.

Loading the extension requires no build step, Node.js, or development dependencies. After changing runtime files, reload the extension, refresh webpages, and reopen settings, the popup, and the PDF reader.

## Quick start

1. Open settings and choose the default service, source language, and target language in **General**. Configure services that need credentials or a custom endpoint under **Translation services** first.
2. Click the floating button on a webpage to translate; click again to cancel. Point at a paragraph and press **Shift** to translate or restore that paragraph.
3. For PDFs, open the reader from the floating toolbar, extension popup, or settings tools, choose a file, and start translation.

| Webpage action | Result |
| --- | --- |
| Hover over the floating button or expand it with the keyboard | Access translation controls, settings, PDFs, and feedback |
| Drag the floating button | Save its position; release near a side edge to snap to it |
| Use the context menu | Translate the page or selected text |
| Use the translation shortcut | Start or cancel page translation; configure it at `chrome://extensions/shortcuts` |

The suggested shortcut is **Ctrl+Shift+Y**, or **Command+Shift+Y** on macOS. Your Chrome shortcut configuration determines the actual keys. Automatic translation is off by default; disabling it does not stop an active page session, which must be canceled separately.

## Webpages

Choose bilingual or translation-only reading. After page translation starts, visible content continues to translate as you scroll and the page updates. Canceling restores the original text and stops that page's session. New requests pause while the page is hidden; requests already sent may finish.

Translation preserves webpage nodes and supports open Shadow DOM and accessible cross-origin or nested iframes. Back and forward navigation restores existing translations and the paused state.

The source language defaults to automatic detection and the target language follows the browser by default. Interface language and translation target are separate settings. Supported translation languages depend on the selected service.

## PDF reading and export

Open a local file or authorize a direct online PDF source, up to **50 MiB** per file. The reader offers thumbnails, page navigation, zoom, rotation, password entry, and original, translated, or bilingual views.

- **OCR** recognizes scanned pages and mixed regions on your device. English and Simplified Chinese models are bundled; other supported models download on demand or can be imported as the exact .traineddata revision linked in the reader, with size and SHA-256 verification. Automatic source detection uses the bundled models; for other OCR languages, select the source language and prepare its model.
- **Local resources**: the reader's Settings → Advanced settings and local resources uses a shared list for export fonts and OCR models. Each row shows the name/language, size, status, and actions; progress, errors, and retry appear on the affected resource. Downloads can be cancelled and installed resources deleted or reused offline. Font guidance is grouped below the list and collapsed by default. Export fonts match the actual text; missing fonts are reported or downloaded on demand during export. Both resource sections provide format guidance and official download links. Local TTF/OTF fonts can be imported as automatic fallbacks after validation, up to 20 MiB each, 8 fonts and 64 MiB total. Imports stay on this device; they do not add cursive shaping or bidirectional layout support.
- **In-place revisions** let you draw, move, and resize text boxes, edit text and font styles, preview changes, and save locally.
- **Independent drafts** support text and paragraph formatting, tables, images, find and replace, undo and redo, and local saving.

| Export option | Contents |
| --- | --- |
| Original PDF | Complete source file with unchanged source bytes |
| Translated PDF · Preserved layout | Safe in-place overlays and saved revisions, with overflow translations in an appendix |
| Translated PDF · Structured reading | Automatic layout from recognized structure, with continuation pages as needed |
| Export page draft | Independent editor changes and their continuation pages, through browser print preview |

Automatic translated PDF export includes saved in-place revisions and **excludes independent draft changes**. Translation export supports the current page, a custom range, or all pages, up to 50 source pages at once. Missing or incomplete translations require a choice to translate them or retain untranslated content.

Stopping translation keeps successful results. Canceling a page translation clears that page's in-place translations and revisions; retranslating clears its old results before translating again. The latter two actions preserve other pages and independent drafts.

Online PDF requests omit cookies and referrers and do not follow redirects. Download login-protected files, sharing pages, or redirected links first, then open the file locally.

## Translation services

| Service | Requirements |
| --- | --- |
| Google Translate, MyMemory | No account configuration; network and service limits apply |
| Baidu Translate | App ID, key, and a successful connection test for the current credentials |
| Cloud AI presets | Your own key, endpoint, and model, using an OpenAI-compatible API |
| Custom models | Endpoint and model, credentials and domain permission as needed; up to 20 added entries |

Presets include OpenAI, DeepSeek, Qwen, Zhipu GLM, Kimi, Volcengine, MiniMax, StepFun, SiliconFlow, Baidu Qianfan, ModelScope, and LongCat. A preset does not establish model access, remaining allowance, or current availability.

Local `localhost` and `127.0.0.1` endpoints require no key, but their server must already be running. Remote AI endpoints must use HTTPS; HTTP is allowed only for those loopback addresses. Manage connection settings, request rate, and concurrency in each service's details. Provider billing and data policies apply.

## Personalization

| Settings entry | Options |
| --- | --- |
| General | Default service, source language, and target language |
| Appearance and display → Interface appearance | Interface language, system/light/dark appearance, and sixteen themes |
| Appearance and display → Translation display | Bilingual or translation-only mode; translation font, scale, color, weight, line height, and paragraph spacing |
| AI prompts | Styles, custom templates, favorites, history, import/export, and translation tests |
| Glossary | Source-term protection, fixed translations, search, filters, and import/export |
| Behavior | Automatic translation, hover behavior, floating quick menu, and shortcut switch |
| Translation tools / About | PDF reader, version, and links to the Chrome Web Store, privacy information, help, the change log, and feedback |

The floating quick menu uses one card-folding design: an entry and a connected vertical action area. It unfolds upward when space below is insufficient and scrolls internally in small windows. Translation/cancel clicks, optional hover expansion, keyboard controls, four existing actions, dragging, and saved positions remain available. Expanding does not move the entry. While translating, the brand icon remains visible inside a thin progress ring; completed, incomplete, and paused states share a solid visual style. Reduced-motion preferences are respected.

**Interface appearance** supports English, Simplified Chinese, Traditional Chinese, Japanese, and Korean; other browser interface languages fall back to English. Midnight Cyan with system-following appearance is the default. The sixteen palettes are grouped into Classic, Blues & greens, Warm tones, and Reds & purples. Every theme has light and dark variants and changes extension surfaces while preserving webpage and document paper colors.

**AI prompts** offers seven built-in styles, six visual preferences, and advanced instructions, with custom templates, favorites, and JSON import/export. Each custom template keeps up to five previous versions. The webpage panel and PDF toolbar offer temporary choices; running tasks retain their starting prompt configuration. Local previews send no requests. Translation tests and comparisons call your configured AI service and may incur charges. Other translation services do not use prompt templates.

**Glossary** supports built-in source-term protection, fixed translations by target language, and JSON import/export. Custom rules take precedence over built-in rules; a blank translation preserves the source term. Limits are 500 custom rules and 256 KiB per glossary import. Both prompt and glossary import areas provide sample JSON downloads and format guidance.

See the [user guide](https://cherubr.github.io/yezhiyi-public/help/en.html) for detailed instructions.

## Privacy and security

- The extension background sends text directly to your selected service, without a developer-operated translation relay. It does not deliberately attach the page URL or full HTML; the text itself may contain sensitive information.
- Complete PDFs, page images, OCR, revisions, editing, and export layout stay on your device. Models and fonts download on demand; engine code is bundled.
- Keys, endpoint settings, prompts, glossary rules, and request policies stay local. Ordinary preferences may sync through Chrome. PDF revisions, drafts, models, and fonts remain in local databases after the reader closes.
- Local storage has no additional application-level encryption. Provider policies apply to submitted text. Canceling cannot recall text already received or guarantee that charges are avoided.
- Automatic collection skips input values, password fields, editable areas, code, and marked no-translation regions. Explicit Shift translation can override webpage no-translation markers but still skips inputs, editable areas, and code.

See [Privacy and data](docs/privacy-en.html) ([简体中文](docs/privacy.html)) for data flows, permissions, storage, and deletion. The project contains no advertising or telemetry code. The extension records successful-task counts, review invitation timing, and invitation choices locally without uploading them.

## Known limitations

- Closed Shadow DOM, Chrome internal pages, and system dialogs are unsupported; iframe access depends on site permissions and sandbox restrictions. Video, audio, and subtitle translation are not integrated.
- Language options do not guarantee support by every service. Some short MyMemory requests need an explicit source language.
- There is no standalone image-file OCR entry point. Inserting images in the editor is an editing feature.
- Complex PDF tables, mixed layouts, inline formulas, scan noise, vertical text, and special fonts may retain original content or fall back. Exact reproduction of every PDF layout is not guaranteed.
- Editor graphics remain bitmaps; individual elements inside them cannot be edited. Fixed footers and automatic continuation-page numbering are unsupported.
- Font coverage is limited. Missing glyphs or unsupported layout can block export; some languages need downloaded fonts. Simulated bold and italic may differ from the local preview.

## Report an issue

Use the [public issue tracker](https://github.com/cherubr/yezhiyi-public/issues). Include the extension and Chrome versions, steps to reproduce, and actual behavior. Do not attach keys, private documents, or unredacted requests.
