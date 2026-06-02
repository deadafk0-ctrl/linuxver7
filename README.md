# winver7-replica

A pixel-perfect, native Qt6/Python recreation of the classic Windows 7 "About Windows" (winver) dialog box, optimized for KDE Plasma 6 desktop customization.

## Features

- **KDE Plasma 6 Native Performance**: Built on pure Qt6 architecture to blend cleanly with the modern Plasma desktop environment.
- **Dynamic Proportions**: Automatically centers and scales branding imagery smoothly without vertical stretching or resolution distortion.
- **Two-Tone Layout**: Implements the official design spec separating content spaces into an upper crisp-white information canvas and a lower light-gray action bar.
- **Dynamic Path Allocation**: Automatically identifies individual host system environment parameters to assign localized assets and current username strings seamlessly.

## Dependency Installation

Before running the application, install Python 3 and the PyQt6 bindings using your distribution's package manager:

### Arch Linux
```bash
sudo pacman -S --needed python python-pyqt6
```

### Fedora
```bash
sudo dnf install python3 python3-pyqt6
```

### Debian / Ubuntu / Linux Mint
```bash
sudo apt update
sudo apt install python3 python3-pyqt6
```

## Installation

1. Move your Windows 7 banner image asset to your local pictures path:
   ```bash
   ~/Pictures/winver7.png
   ```

2. Clone this repository or copy the code block into a file named `winver`.

3. Move the binary file to your local system paths and grant executable permissions:
   ```bash
   sudo cp winver /usr/local/bin/winver
   sudo chmod +x /usr/local/bin/winver
   ```

4. Launch the application from your terminal prompt:
   ```bash
   winver
   ```
