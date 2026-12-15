# Windows Light

A light Omarchy theme based on the Visual Studio 2026 **Cool Breeze** color theme
(built on the Light base theme). The palette was taken from Visual Studio's own theme data:

- `accent` `#1e394a` from the Cool Breeze accent and window border
- `selection` `#a7c6db` from the Cool Breeze environment background
- surfaces and text from Visual Studio's Light shell (`#f7fafc`, `#f3f3f3`, `#1b1b1b`, `#616161`)
- syntax colors from the editor defaults: keywords `#0000ff`, control keywords `#8f08c4`,
  types `#2b91af`, comments `#008000`, methods `#74531f`

![Windows Light preview](preview.png)

## Installation

```bash
omarchy theme install https://github.com/matheus-madureira/omarchy-windows-light-theme
```

Or open the Omarchy menu with `Super + Alt + Space`, choose `Install > Style > Theme`
and paste the repository URL.

## Contents

- `colors.toml`: the palette Omarchy generates every app's colors from
- `backgrounds/`: five tropical wallpapers; `1-sunny-palm-beach.jpg` is the default
- `preview.png`: the screenshot shown in the theme switcher
