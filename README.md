# JSON Formatter — Feedback

[English](README.md) | [中文](README_zh.md)

This repo is for collecting feedback and suggestions for [JSON Formatter](https://json.site).

Thanks for using JSON Formatter!

If you run into any issues or have ideas, feel free to let me know.

## How to Submit

- Go to [GitHub Issues](https://github.com/bygo/json.site/issues) and create a [new Issue](https://github.com/bygo/json.site/issues/new)
- Briefly describe your problem or suggestion
- Attach screenshots or sample JSON if needed

I'll check and get back to you as soon as I can. Thanks!

## Changelog

### 2026-12-05

- **JSON comparison** — match fields by key and highlight changes within strings and numbers. Invalid JSON falls back to a text diff.
- **Agent** — the sidebar opens at 30% width and expands to 50%. Paste JSON objects or arrays as attachments, or use smart repair on inputs up to 50 KiB.
- **Plans and payments** — new annual plans cost US$19 for Plus and US$59 for Pro. WeChat Pay is available in the Chinese interface.
- **Footer** — check remaining Agent quota in the toolbar. The coffee icon is now beside GitHub, leaving only “Remove ads” under the ad.

### 2026-11-15

- **JSON Agent upgrade** — multi-step processing with inspectable execution steps, queued requests, pause and regenerate controls, plus token usage and estimated cost
- **JSON attachments** — paste or edit JSON as an attachment; open pending and sent attachments in a syntax-highlighted viewer
- **Custom models** — subscribers can save and switch between model providers, API URLs, models, and API keys; configurations are stored in the browser
- **Plus / Pro plans** — added plans with built-in Agent allowances, remaining monthly quota, plan-change previews, and in-app cancellation of renewal
- **Editor isolation** — Agent edits stay in the current pane and remain undoable; switching from one pane to two no longer triggers an overwrite of the other pane
- **Table performance** — automatic column widths use the current page, with fewer repeated measurements and unnecessary cell renders

### 2026-11-08

- **JSON Agent** — use natural language to query, analyze, and transform JSON, process attachments, and export JSON, CSV, or Excel; removed the previous AI repair button
- **Editable diff** — edit either side and drop files into the target pane; switching comparison mode preserves undo history, selections, and the active pane's scroll position, with automatic data binding paused during comparison
- **Toolbar layout** — consolidated settings in a fixed-height bottom toolbar with horizontal scrolling on narrow screens
- **Draft saving** — improved saving of both panes and handling of rapid switches between history entries
- **Share navigation** — opening another share link in the same tab now loads its JSON without a page refresh and ignores outdated loading results
- **Copy and export feedback** — copy success appears only after the clipboard write succeeds; Excel export offers download without an unsupported copy action

### 2026-11-01

- **Ad-free subscriptions** — added monthly and yearly subscriptions with embedded checkout and Google / GitHub account binding to restore access
- **More editing space** — removed the large page header and kept the locked editor layout stable when advertisement spacing changes
- **Support the project** — added a Buy Me a Coffee link

### 2026-10-31

- **Open JSON from a link** — load and format URL-encoded JSON via `#json=`; existing compressed share links remain supported
- **Large integers in share links** — fixed precision loss when generating share links and when loading them in the lightweight editor
- **AI guide** — added a [guide for AI agents](https://json.site/docs/ai) with JavaScript and Python examples for generating viewer links, plus a documentation index at `/llms.txt`
- **Sharing FAQ** — added sharing instructions, an example link, and data privacy reminders to multilingual FAQs; feedback links now point to GitHub Issues

### 2026-10-24

- **Page not found** — invalid URLs now show a dedicated 404 page with a link back to JSON Formatter

### 2026-10-21

- **Home navigation** — added a JSON.site logo and link in the header to return to your language's homepage

### 2026-10-17

- **Caching improvements** — improved caching of editor resources for repeat visits while keeping update files fresh

### 2026-10-16

- **Privacy indicator** — added a dismissible browser-local processing reminder in the toolbar; hiding it is remembered
- **AI repair wording** — clearer labels and privacy notice explain that AI repair uploads data for processing

### 2026-09-16

- **JSONC** — settings toggle to allow JSON comments and trailing commas; formatting keeps comments

### 2026-09-15

- **Share JSON** — toolbar button builds a compressed share link in the URL hash; opening it restores the data

### 2026-08-12

- **Link open fix** — clicking http(s) links with query params in the editor no longer mangles `=` and `&`

### 2026-08-09

- **Graph expand / collapse all** — toolbar button expands or folds every structural node in one click
- **Clickable edges** — wider hit targets; click a link to select the child node and highlight the chain
- **Smarter fold** — collapsing a node keeps child expand state so re-opening restores the previous layout
- **Faster pinch / trackpad zoom** — wheel and pinch zoom sensitivity doubled for quicker navigation

### 2026-08-08

- **Local-data privacy tip** — History panel shows a dismissible banner
- **Clearer graph text (Windows)** — fixed blurry labels when zoomed

### 2026-08-05

- **Graph view** — explore JSON as an interactive graph (pan, zoom, fullscreen, fit view)
- **Scalar arrays & highlighting** — graph nodes color scalars by type; scalar arrays show inline with per-element colors

### 2026-08-01

- **Tree font size** — tree values follow the global font size setting
- **Toolbar layout** — action bar wraps more cleanly on narrow screens

### 2026-07-30

- **Tree double-click edit** — fixed double-click to edit keys/values in the tree
- **Export fixes** — clearer errors for invalid JSON; more reliable multi-format export

### 2026-07-29

- **Editor scroll CLS** — reduced layout shift while scrolling the editor
- **Cell edit** — fixed accidental double-enter when starting cell edit

### 2026-07-27

- **Multi-format import/export** — upload and export CSV, Excel, YAML, XML, JSONL, Markdown, SQL, and more

### 2026-07-24

- **Tree virtual scrolling** — large JSON trees stay smooth
- **Column drag** — reorder table columns by dragging headers
- **Tree edit** — double-click a tree node to edit it

### 2026-07-21

- **Toggle columns** — hide table columns; edit them via the button in the top-left corner cell
- **Box-select delete** — select cells by box-drag and delete them

### 2026-07-08

- **JSON Path syntax update** — updated to standard JSON path syntax
- **Major table refactor** — virtual scrolling, Cartesian product select/copy, reworked UX

### 2026-06-28

- **One-click screenshot** — capture the formatted JSON as an image in a single click
- **Multi-language** — switch the interface language

### 2026-06-07

- **JSON path** — place the cursor on a node to extract its path (e.g. `[2].article.name`) straight into the filter
- **Keyboard shortcuts panel** — view and customize shortcuts, with browser default keys handled cleanly
- Fixed a scroll glitch when unfolding

<!-- changelog-synced: 76fa918137fb3512d6dbbc4ce9364bbd665a683e -->

## Star History

<a href="https://www.star-history.com/?repos=bygo%2Fjson.site&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=bygo/json.site&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=bygo/json.site&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=bygo/json.site&type=date&legend=top-left" />
 </picture>
</a>
