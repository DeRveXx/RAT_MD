# RAT in Rust

**Author:** David Peinado

> **Why this repository only contains a README**
>
> The source code of this project is kept in a private repository. Since the tool is a remote administration tool (RAT), I don't think it's appropriate to publish it openly, so this repository exists only to document the project. I use Git for version control and to keep a record of how the project evolves.

---

## About the project

A remote administration tool written in **Rust**, built on top of the Windows API through the [`windows-rs`](https://github.com/microsoft/windows-rs) crate. It includes a server with a graphical interface, a builder that generates customized clients, a remote console, and remote monitor and camera streaming.

I started the project on my own initiative, outside of any academic requirement. Once it had grown far enough in scope, I presented it as my Bachelor's thesis. Everything from version 2.0 onwards was developed after the thesis was submitted, and the project is still active today.

## Project history

| Version | Stage | Summary |
|---|---|---|
| 1.x | Bachelor's thesis | Initial implementation: server GUI, client builder, remote console, and first version of the monitor and camera streaming. |
| 2.x | Post-thesis | Continued development on my own: feature work and groundwork for the architectural rewrite. |
| 3.0 | Post-thesis | Full rewrite of the communication core and internal architecture. |
| 3.1 | Post-thesis | TLS 1.3 encrypted transport over port 443. |
| 3.2.1 | Post-thesis | Full-featured remote file manager. |

<details>
<summary>v3.2.1.x patch versions</summary>

| Version | Summary |
|---|---|
| 3.2.1.2 | Bug fixes for the initial File Manager release. |
| 3.2.1.3 | Rename, Delete, CreateFolder, Upload, Search, ZipDownload, DownloadFolder. |
| 3.2.1.4 | Back/Forward navigation, status bar, drag & drop upload, double-click, folder sizes. |
| 3.2.1.5 | Icons fix, recursive download fix, UI improvements. |
| 3.2.1.6 | Execute, Open Remotely, download fix. |
| 3.2.1.7 | Attributes submenu, toolbar, navigate up. |
| 3.2.1.8 | Properties dialog: enable checkboxes, adjusted height. |
| 3.2.1.9 | Connection panel: country flags, latency, reorganized columns. |

</details>

### Main changes in v3.0

1. Complete refactor of the communication protocol.
2. Unified messaging architecture.
3. Stabilized monitor and camera streaming.
4. Reduced CPU usage.
5. Modular restructuring of the UI layer.
6. Improved stream handling and synchronization.

### v3.1 — Encrypted transport (TLS)

Client–server traffic is now encrypted with TLS 1.3 over port 443.

### v3.2.1 — Remote File Manager

Windows Explorer–style remote file manager:

- Drive enumeration, directory listing, and search
- Toolbar with quick-access buttons (Back/Forward/Up/Refresh/Upload/Download/New Dir/Delete)
- Downloads: individual, recursive (with empty directory support), and ZIP-compressed
- Uploads with drag & drop support
- Execute and Open Remotely (download to temp and auto-open)
- Rename, delete, and create folders
- Remote attribute toggling (Hidden/System/Read-only)
- Properties dialog with real file icons (SHGetFileInfoW)
- Multi-selection, keyboard shortcuts (F5/F2/Del/Backspace/Enter/Ctrl+C), mouse back/forward
- File transfers tab with progress bars
- Console improvements: command history, colored output
- Connections panel: country flag icons, latency display, colored rows, proper selection highlighting

<details>
<summary><h3>v3.2.1.x — Patch details</h3></summary>

#### v3.2.1.2 — Bug Fixing

- Bug fixes for the initial File Manager release

#### v3.2.1.3 — File Manager New Features

- Inline rename with F2
- Delete files and folders remotely
- New directory creation
- File upload to remote machine
- File search within current directory
- Download folders as compressed ZIP
- Recursive folder download

#### v3.2.1.4 — File Manager Improvements

- Back/Forward navigation with mouse buttons
- Status bar with item count and current path
- Drag & drop upload support
- Double-click open/execute
- Folder sizes display
- Context menu without selection
- Download throttling for stability

#### v3.2.1.5 — File Manager Polish

- Correct file type icons display
- Recursive folder download fix
- General UI polish and stability

#### v3.2.1.6 — Execute, Open Remotely

- Run files remotely
- Download to temp and auto-open locally
- Download stability improvements

#### v3.2.1.7 — Attributes, Toolbar, Navigate Up

- Toggle Hidden/System/Read-only on remote files
- Toolbar with quick-access buttons
- Navigate to parent directory

#### v3.2.1.8 — Properties Dialog Fix

- Enable attribute checkboxes (Read-only, Hidden)
- Adjusted dialog height for better layout

#### v3.2.1.9 — Connection Panel

- Country flag icons rendered via WIC and GDI custom draw (243 embedded PNGs)
- Removed redundant OS and Username columns
- Ping renamed to Latency
- Columns reorganized: Name, IP, PC, OS, Location, Latency, Active Window, Install Date
- Row colors: green (connected), red (disconnected), system highlight on selection

</details>

## Architecture

```
├── cliente/                           # Client source (generated by the builder)
│   └── src/
│       ├── main.rs                    # Overwritten with IP / ports / target name
│       └── mains/
│           └── main_filemanager.rs    # File Manager client logic
│
├── src/                               # Server source
│   ├── main.rs                        # Entry point
│   │
│   ├── ui/                            # GUI modules
│   │   ├── window_server.rs           # Main server window
│   │   ├── window_builder.rs          # Client builder
│   │   ├── window_console.rs          # Remote console
│   │   ├── window_monitor.rs          # Remote screen viewer
│   │   ├── window_cam.rs              # Remote camera viewer
│   │   ├── window_filemanager.rs      # Remote file manager
│   │   └── flags.rs                   # Country flag icons (243 embedded PNGs)
│   │
│   └── conectivity/                   # Communication and protocol layer
│       ├── server_conection.rs        # TLS 1.3 connection management
│       ├── messaging.rs               # Internal messaging system
│       ├── protocol.rs                # Message headers and types
│       ├── tls.rs                     # TLS configuration
│       ├── file_protocol.rs           # File Manager protocol
│       └── file_transfer.rs           # Chunked file transfers
│
├── Cargo.toml
└── README.md
```

## What I took away from it

Building the tool end to end — protocol design, real-time streaming, and Windows API integration in Rust — gave me a much more concrete understanding of how this class of software behaves on a host and on the wire: what it looks like to endpoint telemetry, which artifacts it leaves behind, and where the detection opportunities are. That perspective is a large part of why I find defensive security work interesting.
