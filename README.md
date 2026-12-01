## Overview

The **Wildmender Backup Manager – ReShade Frame Limiter Configurator** provides a lightweight graphical interface and script support to adjust ReShade’s frame‑limiting settings for games managed by WildMender Backup Manager. It streamlines the process of synchronising backup profiles with optimal visual performance, ensuring a smooth gaming experience on Windows.

---

## Features

- **Simple UI** – Intuitive windows‑based panel for selecting games and configuring frame limits.
- **Script integration** – Supports custom batch or PowerShell scripts to automate configuration steps.
- **Profile awareness** – Detects existing WildMender backup profiles and applies matching ReShade settings.
- **Live preview** – Shows estimated FPS impact before saving changes.
- **Portable** – No installation required; run directly from the extracted folder.
- **Open source** – Fully transparent code under the MIT License.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue" alt="Download"></a>

2. Extract the archive to a location of your choice.

3. Run `WMFrameLimiterConfigurator.exe`. No additional dependencies are needed.

---

## Usage

### 1. Launch the configurator

- Double‑click the executable.
- The main window lists all games detected by WildMender Backup Manager.

### 2. Select a game

- Click on the desired title.
- Existing ReShade configuration (if any) will be displayed.

### 3. Set frame limit

- Choose a preset (30 FPS, 60 FPS, Unlimited) or enter a custom value.
- Use the **Preview** button to see an estimated performance change.

### 4. Apply changes

- Press **Save & Apply** to write the new settings to the game’s ReShade configuration file.
- The configurator will also update the corresponding WildMender backup profile to keep everything in sync.

### 5. Optional scripting

- Place a script file (`*.bat` or `*.ps1`) in the `scripts` folder.
- From the UI, click **Run Script** and select the script to execute custom actions (e.g., backup restoration, log cleanup).

---

## Configuration File

The configurator writes a `` file alongside the game’s ReShade folder:

```ini
#
[FrameLimiter]
Enabled=true
TargetFPS=60
```

You may edit this file manually if you prefer direct text editing.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Implement your changes, ensuring code style consistency.
4. Open a pull request with a clear description of the changes.

See `CONTRIBUTING.md` for detailed guidelines.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

---

## Support

If you encounter issues or have questions, please open an **Issue** on GitHub. Provide the following information to help us assist you quickly:

- Game name and version
- WildMender Backup Manager version
- ReShade version
- Steps to reproduce the problem

---

Enjoy smoother gameplay with perfectly tuned frame limits!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```