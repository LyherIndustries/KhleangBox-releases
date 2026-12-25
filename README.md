<div align="center">
  <img src="./logo.svg" alt="KhleangBox Logo" width="96" />
  <h1>KhleangBox</h1>
  <p><strong>ឃ្លាំង</strong> — A fast, lightweight desktop file explorer for S3-compatible object storage.</p>
  <p>Built by <strong>Lyher Industries</strong> · Companion to <strong>SastraPad</strong></p>

  <p>
    <a href="https://github.com/LyherIndustries/KhleangBox-releases/releases/latest"><strong>⬇ Download Latest Release (Windows)</strong></a>
  </p>
</div>

---

> **Note:** This repository is for **public app downloads and user documentation only**. Source code is not hosted here.

## Download

| Platform | Package | Link |
| :--- | :--- | :--- |
| Windows (64-bit) | Installer (`.exe` / `.msi`) | [Latest Release](https://github.com/LyherIndustries/KhleangBox-releases/releases/latest) |

## Features

- **Native File Explorer Experience**
  - Clean left sidebar separating **Storage Config** (endpoint & credentials) and **Bucket Config** (add/edit/remove multiple buckets under one storage).
  - Single-click folder navigation, clickable breadcrumb address bar, List & Grid views, sorting, and instant folder search.
  - Right-click context menu for both files and folders.
- **Full File & Folder Management**
  - Upload files or entire folders, **New File**, **New Folder**, **Rename** (`F2`), **Delete** (`Delete`), and **Move** (drag a file onto a folder).
  - **Drag & Drop** from PC → S3, S3 → S3, and S3 → PC.
  - **Download All / Download Folder** — choose **ZIP Archive (`.zip`)** or **Raw Files** preserving subfolder structure.
  - **Live Transfer Panel** at the bottom-right — click to expand and monitor active/completed downloads, progress bars, file counts, and bytes.
- **Inline Media Previews (No Download Needed)**
  - **Images:** PNG, JPG, GIF, WebP, SVG, ICO, BMP, AVIF
  - **Video:** MP4, WebM, MOV, M4V, OGV, MKV
  - **Audio:** MP3, WAV, OGG, M4A, FLAC, AAC
  - **Documents & Code:** PDF, JSON, Markdown, TXT, CSV, XML, HTML, CSS, JS/TS, Rust, Python, SQL, YAML, TOML, logs
  - Expandable lightbox viewer for images, videos, PDFs, and text.
- **Access & Share**
  - Live **Public / Private** status column right in the file list.
  - Toggle **Make Public** / **Make Private** ACLs, copy direct URL, or generate **Temporary Public Links** with expiration presets (`1h`, `6h`, `24h`, `7d`) or custom date/time (up to 7 days).
- **Encrypted Credential Vault**
  - All saved S3 credentials are encrypted locally on your computer with **AES-256-GCM + Argon2**.
  - Protected by your app password and **6 single-use recovery codes** (with **Download `.txt`** and **Copy all**).
  - Includes **Change password**, **Regenerate recovery codes**, and **Reset app** options.
- **Bilingual UI & Themes**
  - **English** (`Roboto`) and **Khmer / ភាសាខ្មែរ** (`Kantumruy Pro`).
  - **Dark** and **Light** themes.

## Quick Start

1. Download and install **KhleangBox** from [Releases](https://github.com/LyherIndustries/KhleangBox-releases/releases/latest).
2. On first launch, **create an app password** and **save your 6 recovery codes** (download `.txt` or copy them somewhere safe).
3. Click **+ Add Storage** in the left sidebar and enter:
   - **Storage Name** *(e.g. Cloudflare R2, Office MinIO, AWS Prod)*
   - **BASE_URL** *(your S3-compatible endpoint URL)*
   - **ACCESS_KEY**
   - **SECRET_KEY**
   - **First BUCKET_NAME** *(optional — you can add more buckets anytime with `+`)*
4. Click a bucket in the sidebar to browse and manage your files!

### Supported S3-Compatible Providers

- Amazon S3
- Cloudflare R2
- MinIO / self-hosted S3
- Wasabi
- DigitalOcean Spaces
- Backblaze B2 (S3-compatible API)
- DaunPenh Cloud / Ceph RGW

*(Note: some providers like Cloudflare R2 manage public access at the bucket level instead of object ACLs; temporary signed links work on all providers.)*

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `F5` / `Ctrl+R` | Refresh folder |
| `Backspace` | Go to parent folder |
| `Alt+←` | Go back |
| `Ctrl+F` | Search current folder |
| `Ctrl+U` | Upload files |
| `Ctrl+Shift+N` | New folder |
| `Ctrl+N` | New file |
| `Ctrl+,` | Open settings & shortcuts |
| `F2` | Rename selected item |
| `Delete` | Delete selected item |
| `Esc` | Close dialog / preview |

## Privacy & Security

- KhleangBox connects **directly** from your computer to your S3 endpoint using AWS Signature Version 4.
- There is **no** KhleangBox cloud server, tracking, or telemetry.
- Saved credentials stay on your device, encrypted inside `workspace.vault`.

## Changelog

### v0.1.0
- Initial public release of KhleangBox for Windows.
- Separated Storage & Bucket sidebar management.
- Inline preview for images, video, audio, PDF, and text/code.
- Access & Share with live Public/Private status and expiring signed links.
- Drag & drop (PC ↔ S3 & S3 → S3), Rename (`F2`), New File, New Folder, Download All (ZIP / Raw Files), and live transfer progress panel.
- Encrypted credential vault with 6 recovery codes (`.txt` download & copy).
- English (`Roboto`) & Khmer (`Kantumruy Pro`) localization, Dark/Light themes, and Keyboard Shortcuts guide.
