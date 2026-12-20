<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="iWebFM — Single-file self-hosted PHP web file manager" />
  <img src="./assets/marquee.svg" width="100%" alt="Single File PHP / Argon2id Pattern / Code and Hex Editors / Archive Browser / Table Editor / Media Players" />
</div>

<br />

<p align="center">
  <a href="#01--overview"><strong>01&nbsp;OVERVIEW</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#02--capabilities"><strong>02&nbsp;CAPABILITIES</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#03--editors"><strong>03&nbsp;EDITORS</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#04--deploy"><strong>04&nbsp;DEPLOY</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#05--security"><strong>05&nbsp;SECURITY</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#06--contact"><strong>06&nbsp;CONTACT</strong></a>
</p>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="01--overview"></a>

## 01 / OVERVIEW

**iWebFM** is a self-hosted web file manager distributed as a single PHP file (`iWeb_File_Manager.php`). Upload it to any PHP-capable server, draw a gesture pattern to configure your unlock lock, and operate a complete file browser with built-in viewers, editors, archive browsing, and storage analytics.

No database. No Composer. No npm. No build step.

<br />

<div align="center">
  <img src="./assets/specs.svg" width="100%" alt="Specifications — 1 File, PHP 7.4+, Argon2id, 200+ formats" />
</div>

<br />

<div align="center">
  <img src="./assets/architecture.svg" width="100%" alt="Request Lifecycle — Deploy, Unlock, Manage, Inspect and Edit" />
</div>

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="02--capabilities"></a>

## 02 / CAPABILITIES

| Domain | Capabilities |
| :--- | :--- |
| **Authentication** | 3x3 pattern-gesture unlock grid (minimum 4 dots), Argon2id server-side hashing, `session_regenerate_id()` on login, timing-safe verification with deliberate delay on failure |
| **File Operations** | Browse, upload, bulk upload, download, rename, delete, copy, move, create empty files and folders, dot-prefix hiding with toggle |
| **Navigation** | List and grid layouts, sort by name / date / size, category filter chips (Documents, Images, Videos, Audio, Others), live recursive search |
| **Bulk Actions** | Long-press multi-select on touch and right-click on desktop: Archive, Download, Copy, Move, Delete, Hide, Bulk Rename |
| **Storage Analysis** | Dashboard showing used, free, and total quota (default 5 GB, configurable in Settings) with segmented usage bar and category breakdown |
| **Pretty URLs** | Auto-generated `.htaccess` bounded by `# BEGIN FMAccess` / `# END FMAccess` markers; hash routing (`#files`, `#images`, `#videos`, `#audio`, `#archives`, `#documents`, `#settings`, `#about`) |
| **Smart Text Detection** | Encoding detection for UTF-8, UTF-16LE/BE, Windows-1252, ISO-8859-1, Shift-JIS, EUC-JP, GB18030, Big5, and KOI8-R |
| **Themes & Layout** | Light (default), Dark, and Eye Care modes persisted to `localStorage`; responsive from 320px mobile to 4K desktop |

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="03--editors"></a>

## 03 / VIEWERS &amp; EDITORS

| Module | Supported Formats | Notes |
| :--- | :--- | :--- |
| **Code Editor** | 200+ text and source extensions | Ace Editor, GitHub Dark theme, automatic syntax detection, live autocompletion, snippets |
| **Hex Editor** | Any file up to 8 MB | Paginated, adaptive columns (8 mobile / 16 desktop), byte selection, search (Offset / Hash / ASCII), fill, copy block |
| **Table Editor** | `xlsx`, `csv`, `tsv` | In-browser grid editor with row and column insertion, saves back to original format |
| **Archive Browser** | `zip` | Lists contents, previews inner files, supports password-protected archives |
| **Image Viewer** | `jpg`, `png`, `gif`, `webp`, `bmp`, `svg`, `avif`, `heic` | Viewport-fitted preview with Flip control |
| **Video Player** | `mp4`, `webm`, `mov`, `mkv` | Custom playback controls, seek bar, volume, fullscreen |
| **Audio Player** | `mp3`, `wav`, `ogg`, `flac`, `m4a`, `opus` | Custom controls with live frequency visualizer |
| **PDF Viewer** | `pdf` | Inline iframe preview |
| **Binary Fallback** | Any other binary | Clean download prompt displaying file size |

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="04--deploy"></a>

## 04 / DEPLOY

### Requirements

- PHP 7.4 or newer (PHP 8.x recommended)
- Extensions: `mbstring`, `json` (bundled), and `zip` (archive browsing and `xlsx` support)
- Web server: Apache, Nginx, LiteSpeed, or PHP's built-in server
- Write permission on the target directory

### Quick Start

1. Download `iWeb_File_Manager.php` from this repository.
2. Upload it to your target web directory (for example `public_html/fm/iWeb_File_Manager.php`).
3. Open the file URL in a browser.
4. Draw a pattern connecting at least 4 dots, then draw it again to confirm.
5. On first unlock, `.htaccess` rules are generated automatically between `# BEGIN FMAccess` and `# END FMAccess` markers without overwriting existing directives.

### Local Test

```bash
php -S 127.0.0.1:8080
```

Then visit `http://127.0.0.1:8080/iWeb_File_Manager.php`.

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="05--security"></a>

## 05 / SECURITY

- No hardcoded credentials or default passwords.
- Pattern sequences are hashed with **Argon2id** and verified server-side.
- Sessions regenerate their identifier upon unlock via `session_regenerate_id()`.
- Failed unlock attempts incur a deliberate delay alongside timing-safe verification.
- Deploy behind HTTPS in production environments.

<br />

<img src="./assets/divider.svg" width="100%" alt="" />

<a id="06--contact"></a>

## 06 / AUTHOR &amp; CONTACT

- **Author:** Icii
- **Email:** [mail.iciiwhite@gmail.com](mailto:mail.iciiwhite@gmail.com)
- **Repository:** [github.com/iciiwhite/iwebfm](https://github.com/iciiwhite/iwebfm)

---

### LICENSE

Distributed under the MIT License where specified. Add a `LICENSE` file in the repository root if you wish to include the full license text.

<br />

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="iWebFM — Drop it. Unlock it. Manage everything." />
</div>

<p align="center">
  <a href="https://github.com/iciiwhite/iwebfm">REPOSITORY</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/iwebfm/fork">FORK</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/iwebfm/issues">ISSUES</a>
  &nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite">ICIIWHITE</a>
</p>
