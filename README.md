# Frostpunk‑2 Weather Adjuster & Pixel Refinery

**Author:** WindowNodeConverter

A lightweight, open‑source companion for Frostpunk 2 that lets you fine‑tune weather parameters and enhance pixel visuals for a more personalized gameplay experience.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Installation](#installation)
- [Usage & Configuration](#usage--configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Frostpunk 2 offers a rich atmospheric system, but the default settings may not suit every player's taste. This project provides a simple way to adjust precipitation, fog density, temperature extremes, and more. In addition, it includes a pixel‑refinery module that sharpens textures and corrects colour balance, giving the game a refreshed look without altering core assets.

---

## Key Features

- **Dynamic weather control** – modify rain intensity, wind speed, fog thickness, and seasonal temperature ranges.
- **Pixel refinement** – optional filters to sharpen textures, improve contrast, and correct colour drift.
- **Presets & profiles** – save and load multiple configurations for quick switching between playstyles.
- **Non‑intrusive integration** – works alongside the official game client; no file replacement required.
- **Cross‑platform** – compatible with Windows 10/11 and Linux (via Wine).

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `Frostpunk2Adjuster.exe` (Windows) or the provided Linux script.
4. Follow the on‑screen prompts to point the program at your Frostpunk 2 installation directory.

---

### Launching

- **Windows:** Double‑click `Frostpunk2Adjuster.exe`.
- **Linux:** Execute `./run.sh` from the terminal.

### Main Interface

| Section | Description |
|---------|-------------|
| **Weather** | Sliders for rain, snow, wind, fog, and temperature ranges. |
| **Pixel** | Toggle sharpening, contrast boost, and colour correction. |
| **Presets** | Save current settings as a named profile; load any saved profile instantly. |

### Command‑line options (optional)

```bash
# Apply a preset without opening the GUI
Frostpunk2Adjuster.exe --apply-preset "ClearSkies"

# Export current configuration to a JSON file
Frostpunk2Adjuster.exe --export-config config.json
```

### Configuration file

A `settings.json` file is created in the program directory. You can edit it manually for advanced tweaks. Example snippet:

```json
{
 "weather": {
    "rainIntensity": 0.3,
    "fogDensity": 0.1,
    "temperatureRange": { "min": -10, "max": 22 }
 },
 "pixel": {
    "sharpen": true,
    "contrast": 1.15,
    "colorCorrection": "neutral"
 }
}
```

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Submit a pull request with a clear description of changes.

Refer to the [CONTRIBUTING.md](CONTRIBUTING.md) file for coding standards and testing guidelines.

---

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

Enjoy tailoring Frostpunk 2 to your perfect climate and visual style!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```