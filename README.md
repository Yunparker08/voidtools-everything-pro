<h1 align="center">Voidtools Everything Pro - Instant NTFS File Search Utility for Windows 10/11</h1>

<p align="center"><i>Voidtools Everything Pro indexes NTFS and ReFS volumes by reading the Master File Table directly, giving administrators and power users sub-second filename search across local and network drives. This page documents indexing scope, configuration paths, CLI flags, search syntax, and troubleshooting for the Windows build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Voidtools Everything Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://yunparker08.github.io/voidtools-everything-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#index-comparison">Index Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Everything Pro is the licensed edition of the Everything search engine for Windows. It reads the NTFS change journal to keep its index current, supports content search and HTTP/FTP/ETP servers, and exposes a scripting interface for automation.

### What It Does

Queries the NTFS Master File Table and USN journal to maintain a near-instant index of filenames on every indexed volume. Supports wildcards, boolean operators, regex, and content matching for text files. Results are filterable by size, date, attributes, and path.

### Who It Is For

System administrators auditing large file shares, developers locating source artifacts across multi-terabyte drives, and power users managing collections of hundreds of thousands of files. The licensed edition adds content search, ETP/FTP/HTTP servers, and folder indexing for non-NTFS volumes.

### What Ships in the Build

The installer delivers the 64-bit `Everything.exe` GUI, the `es.exe` command-line search tool, and an optional Everything Service used to index volumes without elevation. The Pro license unlocks the HTTP, FTP, and ETP server modules plus file content indexing.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (x64) | Windows 11 23H2 or later |
| CPU | 1 GHz dual-core | 2 GHz quad-core or better |
| RAM | 512 MB | 2 GB (4 GB with content indexing) |
| Display | 1024x768 | 1920x1080 |
| Storage | 30 MB for install, index proportional to file count | SSD for index, HDDs fine for source volumes |
| Indexed File System | NTFS (folder index for FAT/exFAT/ReFS) | NTFS with USN journal enabled |

## Key Features

* **Instant Filename Search** , returns matches from multi-million-entry indexes in under 100 ms on a warm index.
* **USN Journal Sync** , reads the NTFS change journal to update the index without rescanning full volumes.
* **Regex and Boolean Queries** , accepts `regex:`, `content:`, `case:`, and `wfn:` operators in the search bar.
* **Content Indexing** , scans configured file types for text matches across indexed volumes.
* **ETP/FTP/HTTP Servers** , publishes the index to remote clients using the Everything protocol or standard FTP/HTTP.
* **Folder Indexing** , adds FAT, exFAT, and ReFS volumes and network shares that lack an NTFS journal.
* **Bookmarked Filters** , saves named search scopes to the sidebar for one-click recall.
* **`es.exe` CLI** , scriptable query interface returning UTF-8 result lists to stdout.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%APPDATA%\Everything\Everything.ini` | Main settings file including search history, columns, and filters |
| `%APPDATA%\Everything\Filters.csv` | User-defined filter definitions and macros |
| `%APPDATA%\Everything\Bookmarks.csv` | Sidebar bookmark entries |
| `%APPDATA%\Everything\Search History.csv` | Recent query log |
| `%LOCALAPPDATA%\Everything\Run History.csv` | Executed file and command history |
| `%PROGRAMDATA%\Everything\` | Service-level configuration and shared index state |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| `run_as_admin` | `0` | Required for indexing without the Everything Service |
| `start_with_windows` | `1` | Launch tray agent at login |
| `index_network_shares` | `0` | Enable to add UNC paths to the index |
| `enable_content_indexing` | `0` | Toggles text-content scanning, increases RAM use |
| `http_server_enabled` | `0` | Pro-only; serves search UI on a local port |
| `etp_server_port` | `21` | Port for the ETP listener |
| `update_channel` | `stable` | Switch to `beta` for pre-release builds |
| `match_path` | `0` | When `1`, queries match full paths, not just filenames |

## Index Comparison

| Mode | Index Source | First Build Time | Typical Memory | Best For |
|------|--------------|------------------|----------------|----------|
| NTFS volume | Master File Table | 15-60 s per TB | 80-150 MB | Local fixed drives |
| Folder index | Recursive scan | 5-30 min per share | 60-120 MB | Network shares, FAT/exFAT |
| Content index | Tokenized text scan | 30 min-4 h | 300 MB+ | Searching inside documents |
| ETP client | Remote server push | Instant after auth | 40-80 MB | Thin clients on a LAN |
| ReFS volume | ReFS metadata | 20-90 s per TB | 80-150 MB | Windows Server storage |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Focus search bar | `Ctrl+F` |
| Toggle match case | `Ctrl+I` |
| Toggle match whole word | `Ctrl+B` |
| Toggle match path | `Ctrl+U` |
| Toggle regex mode | `Ctrl+R` |
| Open selected file | `Enter` |
| Reveal in Explorer | `Ctrl+Enter` |
| Copy full path to clipboard | `Ctrl+Shift+C` |
| Copy file to clipboard | `Ctrl+C` |
| Show all results / clear query | `Esc` |
| Toggle window visibility (tray) | `Ctrl+Alt+E` (configurable hotkey) |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-search` | `<query>` | Run a query against the running instance and print results |
| `-path` | `<dir>` | Restrict results to a path prefix |
| `-regex` | none | Interpret the query as a regular expression |
| `-case` | none | Enable case-sensitive matching |
| `-wfn` | none | Match whole filename only |
| `-export` | `<file>` | Export results to CSV or TXT |
| `-s` | none | Sort output by name before printing |
| `-n` | `<count>` | Limit results to N entries |

```
es.exe -search "report*.xlsx" -path "D:\Finance" -n 50 -export results.csv
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Match found, results emitted |
| 1 | No results returned |
| 2 | Invalid argument or malformed regex |
| 3 | Everything Service not running |
| 4 | Target path is not indexed |

## Troubleshooting

### Index shows stale or missing files

Newly created files do not appear in results after several minutes.

1. Open **Tools > Options > Indexes** and confirm the volume is listed and enabled.
2. Click **Force Rebuild** for the affected volume to discard the incremental index.
3. Verify the USN journal is active with `fsutil usn queryjournal C:` in an elevated terminal.
4. Restart the Everything Service via `services.msc` if the journal is intact but sync has stalled.

### Everything Service fails to start

The service reports error 1053 or refuses to run under a standard user account.

1. Confirm the service account is `LocalSystem` in `services.msc` properties.
2. Check the Application event log for Volume Shadow Copy or permission entries tied to `Everything.exe`.
3. Reinstall the service using **Tools > Options > General > Install Service** while elevated.
4. If antivirus is blocking, whitelist `%PROGRAMFILES%\Everything\Everything.exe`.

### Content search returns no matches

`content:` queries run but never return hits on text files.

1. Enable **Index > Enable content indexing** on the target volumes.
2. Confirm the file extension is present in the content filter list, otherwise add it under **Index > Content > Include**.
3. Confirm the file is UTF-8 or UTF-16; legacy ANSI codepages may need explicit filter entries.
4. Rebuild the content index after changing include rules.

### Network shares not indexed

UNC paths added to the folder index stay empty in results.

1. Confirm the Everything Service is running under an account that can reach the share.
2. Test access using `dir \\server\share` from an elevated prompt.
3. Add the share under **Tools > Options > Folders** rather than as an NTFS volume.
4. Set **Index network shares** to `1` in `Everything.ini` for periodic rescans.

## FAQ

### Does Everything Pro index ReFS and exFAT volumes the same way as NTFS?

NTFS and ReFS volumes are indexed by reading filesystem metadata directly. FAT, exFAT, and some network volumes are handled via the folder-index path, which is a periodic recursive scan rather than journal-based sync.

### Can the ETP server be secured with a password and TLS?

Yes. The ETP server uses configurable username/password authentication and can be placed behind a TLS-terminating reverse proxy for encrypted transport. Standard HTTP serving on a loopback port is also available for the local browser UI.

### How do I migrate the index to a new machine without rebuilding?

Copy `Everything.ini`, `Filters.csv`, and `Bookmarks.csv` from `%APPDATA%\Everything\` to the new machine, install Everything, then start it with the copied configuration. The index itself rebuilds from the target volumes automatically.

## Notes

Everything is a trademark of Voidtools. Windows, NTFS, and ReFS are Microsoft marks. This page describes the licensed Pro build; feature availability and default values may change between releases, so confirm behavior against the release notes for your installed version.