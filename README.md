# Slimmer iTerm Color Schemes

- [Intro](#intro)
- [Installation Instructions](#installation-instructions)
  - [iTerm2](#iterm2)
  - [Xfce Terminal color schemes](#xfce-terminal-color-schemes)
  - [Visual Studio Code color schemes](#visual-studio-code-color-schemes)
  - [Windows Terminal color schemes](#windows-terminal-color-schemes)
  - [Termux color schemes](#termux-color-schemes)
  - [Vim color schemes](#vim-color-schemes)
  - [Machine-readable schemes (JSONL)](#machine-readable-schemes-jsonl)
- [Usage & Generation](#usage--generation)
  - [Previewing color schemes](#previewing-color-schemes)
  - [Generating themes](#generating-themes)
- [Credits](#credits)

## Intro

This is a streamlined fork of [iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes) containing source color schemes (`schemes/` and `yaml/`) and automated ports exclusively for:

- **iTerm2** (`schemes/`)
- **Termux** (`termux/`)
- **Vim** (`vim/`)
- **Visual Studio Code** (`vscode/`)
- **Windows Terminal** (`windowsterminal/`)
- **Xfce Terminal** (`xfce4terminal/`)

## Installation Instructions

### iTerm2

There are 3 ways to install an iTerm theme:

- **Direct way via keyboard shortcut:**
  - Launch iTerm 2. Get the latest version at [iterm2.com](http://iterm2.com)
  - Type `CMD+i` (`⌘+i`)
  - Navigate to **Colors** tab
  - Click on **Color Presets** → **Import**
  - Select the `.itermcolors` profiles from the `schemes/` folder
  - Click on **Color Presets** and choose a color scheme

- **Via iTerm preferences:**
  - Launch iTerm 2
  - Click on **iTerm2** menu title → **Preferences...** → **Profiles** → **Colors** tab
  - Click on **Color Presets** → **Import** and select `.itermcolors` file(s) from `schemes/`
  - Click on **Color Presets** and choose a color scheme

- **Via Bash script:**
  ```sh
  # Import all color schemes
  tools/import-scheme.sh schemes/*

  # Import all color schemes (verbose mode)
  tools/import-scheme.sh -v schemes/*

  # Import specific color schemes (quotations are needed for schemes with spaces in name)
  tools/import-scheme.sh 'schemes/SpaceGray Eighties.itermcolors' # by file path
  tools/import-scheme.sh 'SpaceGray Eighties'                     # by scheme name
  tools/import-scheme.sh Molokai 'SpaceGray Eighties'           # import multiple
  ```
  - Restart iTerm 2 (quit iTerm 2 completely to reload the configuration file).

### Xfce Terminal color schemes

Copy the `.theme` files from `xfce4terminal/` into `~/.local/share/xfce4/terminal/colorschemes/` and restart Xfce Terminal.

### Visual Studio Code color schemes

Copy the theme content from `vscode/` and paste the content into your [User `settings.json`](https://visualstudio.com).

### Windows Terminal color schemes

Copy the theme content from `windowsterminal/` and paste the content into your `settings.json` inside the `"schemes"` array. Then specify the name of your theme via `"colorScheme"` in `"profiles"`.

### Termux color schemes

Copy the theme content from `termux/` into `~/.termux/colors.properties` and run `termux-reload-settings` to apply the theme.

### Vim color schemes

Copy the `.vim` files from `vim/` into your `~/.vim/colors/` directory. In Vim, run `:colorscheme <scheme_name>` to apply the colorscheme.

### Machine-readable schemes (JSONL)

Committed machine-readable sources:

- `yaml/*.yml` — one YAML file per scheme (best for importers / Nix without XML)
- `windowsterminal/*.json` — Windows Terminal JSON objects

`tools/gen.py` also writes a local `schemes.jsonl` (gitignored): one JSON object per line with the full color map.

## Usage & Generation

### Prerequisites

Install the Python dependencies from the repository root:

```sh
pip install -r requirements.txt
```

### Generating themes

Themes are automatically regenerated via GitHub Actions on pushes to `schemes/**` or `yaml/**` for the five supported targets:

```sh
cd tools
python gen.py -t termux vim vscode windowsterminal xfce4terminal
```

To generate a single theme across those targets:

```sh
cd tools
python gen.py -s "Your Theme Name" -t termux vim vscode windowsterminal xfce4terminal
```

### Previewing color schemes

[preview_theme.py](tools/preview_theme.py) renders a full visual preview in the terminal using inline truecolor escape codes without modifying your active terminal palette:

```sh
# Preview by scheme name
python3 tools/preview_theme.py -s "Your Theme Name"

# Preview from source files
python3 tools/preview_theme.py schemes/Molokai.itermcolors
python3 tools/preview_theme.py "yaml/Clear Dark.yml"

# Browse multiple themes: ← → navigate, q quit
python3 tools/preview_theme.py -s "Molokai" "Dracula"
```

## Credits

- Based on [mbadolato/iTerm2-Color-Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes).
- The schemes _Novel_, _Espresso_, _Grass_, _Homebrew_, _Ocean_, _Pro_, _Man Page_, _Red Sands_, and _Terminal Basic_ are ports of the built-in macOS Terminal schemes.
- The schemes _iTerm2 Default_, _iTerm2 Dark Background_, _iTerm2 Light Background_, _iTerm2 Pastel (Dark Background)_, _iTerm2 Smoooooth_, _iTerm2 Solarized Dark_, _iTerm2 Solarized Light_, _iTerm2 Tango Dark_, and _iTerm2 Tango Light_ are ports from the built-in iTerm2 color schemes.
