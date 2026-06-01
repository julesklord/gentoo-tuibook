<table border="0">
  <tr>
    <td width="200" align="center" valign="top">
      <img src="docs/assets/logo.svg" width="180" alt="gentoo-tuibook logo">
    </td>
    <td valign="top">
      <h1>gentoo-tuibook</h1>
      <p><strong>Terminal UI for the Gentoo Linux handbook</strong><br/>
      <em>Keyboard-driven reader for Gentoo documentation, built with Go.</em></p>
      <p>
        <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=plastic" alt="License MIT"></a>
        <img src="https://img.shields.io/badge/Built%20With-Go-00ADD8?style=plastic" alt="Built with Go">
      </p>
    </td>
  </tr>
</table>

---

<p align="center">
  <img src="docs/shot.png" alt="gentoo-tuibook in action" width="900" />
</p>

---

<!--toc:start-->
- [Overview](#overview)
- [Installation](#installation)
- [Features](#features)
- [Technical Architecture](#technical-architecture)
- [Command Reference](#command-reference)
- [Configuration Guide](#configuration-guide)
- [Gentoo Specifications](#gentoo-specifications)
- [Roadmap](#roadmap)
- [Acknowledgments](#acknowledgments)
- [Contributing](#contributing)
- [License](#license)
<!--toc:end-->

## Overview

gentoo-tuibook provides a terminal-native reader for the Gentoo Linux installation handbook. It uses Bubbletea and Glamour to render handbook content in a keyboard-driven split-pane interface.

The application embeds handbook content using `//go:embed` and supports chapter selection and Markdown rendering. It runs as a standalone binary without external runtime dependencies.

---

<p align="center">
  <img src="docs/assets/demo.gif" alt="gentoo-tuibook demo" width="680" />
</p>

---

## Installation

### Via Go Install

```bash
go install github.com/gentoo-tuibook@latest
```

### From Source

Build the binary using the `Makefile`:

```bash
git clone https://github.com/julesklord/gentoo-tuibook.git
cd gentoo-tuibook
make build
```

Install globally:

```bash
sudo make install
```

### Via Gentoo Portage

Add the ebuild to a local overlay:

```bash
sudo mkdir -p /usr/local/portage/app-text/gentoo-tuibook
sudo cp ebuild/app-text/gentoo-tuibook/gentoo-tuibook-9999.ebuild /usr/local/portage/app-text/gentoo-tuibook/
sudo ebuild /usr/local/portage/app-text/gentoo-tuibook/gentoo-tuibook-9999.ebuild manifest
sudo emerge --ask app-text/gentoo-tuibook
```

## Features

*   **Handbook Browser**: Split-pane interface with chapter list and content viewer.
*   **Markdown Rendering**: Uses Glamour with automatic terminal theme detection.
*   **Link Extraction**: Cycles through URLs in content for terminal-based navigation.
*   **Mode Switching**: Toggles between navigation and reading modes.
*   **Embedded Content**: Includes handbook chapters directly in the binary.
*   **Content Updates**: Scripts pull fresh content from the Gentoo wiki API.
*   **Configurable**: Supports custom theme colors and layout sizes via JSON.

---

## Technical Architecture

The application operates as a standalone Go binary.

```mermaid
graph TD
    User([User]) -->|Keyboard input| Cli(gentoo-tuibook TUI)

    subgraph gentoo-tuibook Application
        Cli -->|Model updates| Bubbletea(Bubbletea Engine)

        subgraph Core Loop
            Bubbletea --> Model[Application Model]
            Model --> View[Terminal View]
            View --> Bubbletea
        end

        Bubbletea -->|Renders| Content[Handbook Content]
        Bubbletea -.->|Optional| Browser(Browser for links)
    end

    Content --> FS[(Embedded MD Files)]
```

### Core Components

- **TUI Engine**: Bubbletea manages the model/view/update loop and input handling.
- **Content Fetching**: Go scripts in `scripts/` pull HTML from the Gentoo wiki and convert it to Markdown.

---

## Command Reference

View the **[Official Docs](docs/wiki/index.md)** for detailed specifications.

*   **[Installation Guide](docs/wiki/development.md)**
*   **[CLI Reference](docs/wiki/index.md)**
*   **[Technical Architecture](docs/wiki/architecture.md)**

### Keyboard Shortcuts

| Key | Mode | Action |
| :--- | :--- | :--- |
| `↑/↓` or `k/j` | All Modes | Move selection or scroll text. |
| `Enter` or `l`/`Right` | List Mode | Open selected chapter. |
| `l`, `Right`, or `Tab` | Read Mode | Enter link navigation mode. |
| `Enter` | Link Mode | Follow selected hyperlink. |
| `o` | Link Mode | Open URL in browser. |
| `h`, `Left`, or `Esc` | Read / Link | Return to list or read mode. |
| `q` or `Ctrl+C` | All Modes | Quit. |

---

## Configuration Guide

The TUI loads settings from a JSON file.

### File Location
- **UNIX / Linux**: `$XDG_CONFIG_HOME/gentoo-tuibook/config.json`

### Parameters

| Field | Default | Description |
| :--- | :--- | :--- |
| `default_arch` | `"auto"` | Hardware architecture manual. |
| `default_lang` | `"auto"` | ISO 639-1 language code. |
| `show_welcome` | `true` | Displays welcome screen on launch. |
| `wrap_width` | `0` | Capping width for word wrap. `0` for dynamic. |
| `custom_style_path` | `""` | Filepath to Glamour JSON stylesheet. |
| `sidebar.width_percent` | `25` | Percentage of terminal width for sidebar. |
| `theme.brand_primary` | `"#ff007f"` | Primary highlight color. |
| `theme.surface_bg` | `"#060608"` | Main background color. |

---

## Gentoo Specifications

The application follows minimalist engineering principles for Gentoo environments.

### 1. Portability
- **Color Detection**: Queries the stdout descriptor to map hex codes to ANSI sequences. Supports TrueColor, 256-color, and 16-color terminals.
- **UTF-8 Support**: Uses fallback tokens for structural elements to ensure rendering in early boot stages.

### 2. Logging
- Redirects logger output to `$XDG_CONFIG_HOME/gentoo-tuibook/debug.log` to prevent TUI corruption.

### 3. Portage Integration
The repository includes a Portage-compliant ebuild utilizing `go-module` eclasses for network-sandboxed compilation.

---

## Roadmap

| Version | Status | Milestone |
| --- | --- | --- |
| **v0.1.0** | ✅ | Handbook browser and Markdown rendering. |
| **v0.2.0** | ⏳ | Search and bookmarks. |
| **v0.3.0** | ⏳ | Multi-architecture support. |

---

## Acknowledgments

- **[Charmbracelet](https://github.com/charmbracelet)** — Bubbletea and Glamour engines.
- **[Gentoo Wiki](https://wiki.gentoo.org)** — Content source.

## Contributing

Submit pull requests for changes. Open an RFC issue first for major updates. See `CONTRIBUTING.md`.

## License

MIT License.

