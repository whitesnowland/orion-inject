# orion-inject

[English](./README.md) | [Português (PT-BR)](./README.pt-BR.md)

A lightweight macOS CLI tool to inject a domain or URL directly into the first blank tab of the [Orion Browser](https://kagi.com/orion/).

## How It Works

`orion-inject` uses macOS `osascript` (AppleScript) to inspect the tabs of Orion's front window in order (from left to right):

1. If no Orion window is open, it creates a new window with the target URL (unless `--strict` is set).
2. It scans the tabs of the front window and injects the URL into the **first blank tab** found (matching `missing value`, empty URL, `about:blank`, or `orion://` internal pages).
3. If no blank tab is found, it opens a new tab at the end of the front window with the target URL (unless `--strict` is set).
4. If the argument has no scheme (`http://` or `https://`), `https://` is added automatically.

## Requirements

- **macOS**
- **Orion Browser** installed
- **zsh** (default shell on macOS)
- **Automation permission**: On first run, macOS will prompt you to allow your terminal to control Orion (*System Settings > Privacy & Security > Automation*).

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/whitesnowland/orion-inject.git
   cd orion-inject
   ```

2. Install the script into `~/.local/bin` and make it executable:

   ```bash
   mkdir -p ~/.local/bin
   cp orion-inject ~/.local/bin/orion-inject
   chmod +x ~/.local/bin/orion-inject
   ```

3. Make sure `~/.local/bin` is in your `PATH` (add to `~/.zshrc` if needed):

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

## Usage

```text
Usage: orion-inject [OPTIONS] <domain-or-url>

Options:
  --strict    Fail with an error if no blank tab is found (do not open a new tab)
  -h, --help  Show this help message and exit
```

### Examples

Inject a domain into the first blank tab (prepends `https://` automatically):

```bash
orion-inject example.com
```

Inject a full URL:

```bash
orion-inject https://example.com/docs
```

Strict mode (only injects if a blank tab already exists; exits with an error otherwise):

```bash
orion-inject --strict example.com
```
