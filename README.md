# System Birth Desklet
# oreced update
A Cinnamon desktop desklet that shows your system's installation date and a live counter of how long it has been alive.

## Preview

```
┌─────────────────────────────────────────┐
│            System Birth                 │
│  Birth: May 3, 2024  14:22:07          │
│  Age:   2y  0mo  13d   17:48:23        │
└─────────────────────────────────────────┘
```

## Features

- Detects system installation date automatically (Arch/Manjaro, Debian/Ubuntu/Mint, ext4 fallback)
- Live uptime counter updated every second (years, months, days, hours, minutes, seconds)
- Color-coded labels — Birth in amber, Age in mint green
- Configurable font sizes, padding, box width, and background opacity

## Installation

```bash
sudo pacman -U cinnamon-desklet-birth-1.0.0-1-any.pkg.tar.zst
```

Then right-click the desktop → Desklets → find **System Birth** → Add.

## Building from source

```bash
makepkg -sf
sudo pacman -U cinnamon-desklet-birth-*.pkg.tar.zst
```

## Configuration

Right-click the desklet → Configure:

| Setting | Default | Description |
|---------|---------|-------------|
| Birth Date Font Size | 14pt | Font size for the birth date line |
| Age Counter Font Size | 13pt | Font size for the live age line |
| Background Opacity | 70% | Slide to 0 for fully transparent |
| Padding | 8px | Space inside the box |
| Minimum Width | 0 (auto) | Force a minimum box width |

## License

MIT
