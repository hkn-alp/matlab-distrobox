# MATLAB Distrobox Environment

An automated, portable setup for running MATLAB via the MathWorks Package Manager (MPM) inside an isolated Ubuntu 24.04 Distrobox container.

This architecture is explicitly designed for immutable operating systems (like NixOS) and Btrfs snapshot workflows (like Snapper). By keeping the container home and application binaries in a dedicated persistent subvolume, it prevents multi-gigabyte MATLAB toolboxes from polluting your root directory or bloating your system rollbacks.

## Features
* **Isolated Footprint:** Installs MATLAB into a custom `--home` and mounted `/opt/apps` volume, keeping host dotfiles and system snapshots clean.
* **Modern Authentication:** Uses `mpm` to bypass legacy license files, allowing you to activate MATLAB via web browser SSO (Campus-Wide Licenses).
* **Bidirectional Browser Integration:** Bridges `xdg-open` inside the container to your host's default browser for SSO and external links, and registers `matlab://` and `mw-matlab://` URI handlers on the host so browser links launch directly into the container.
* **Auto-Shutdown:** Tracks active MATLAB instances and automatically stops the `astro` container (along with `MathWorksServiceHost` and other background daemons) once the last MATLAB window is closed.
* **Wayland & X11 Ready:** Automatically configures graphical environment variables and dark theme flags so the modern Chromium-based MATLAB desktop runs smoothly without white flashes.
* **Clean Uninstall:** Includes a built-in `uninstall` subcommand to remove the container, host desktop entry, and MIME/URI associations, with an optional prompt to purge persistent data.

## Prerequisites
* Linux host environment (NixOS, Fedora Silverblue/Kinoite, Arch, Ubuntu, etc.)
* [Distrobox](https://github.com/89luca89/distrobox) installed.
* Podman or Docker installed.

## Setup Instructions

1. **Clone the repository:**
```bash
git clone [https://github.com/hkn-alp/matlab-distrobox.git](https://github.com/hkn-alp/matlab-distrobox.git)
cd matlab-distrobox

```

2. **Configure your Toolboxes:**
Open `mpm-input-r2026b.txt` and uncomment the specific toolboxes you need (e.g., `product.Aerospace_Toolbox`, `product.Optimization_Toolbox`).
3. **Run the Installer:**
Make the script executable and run it:

```bash
chmod +x setup-matlab
./setup-matlab

```

*The script will ask if you want to run `mpm install` immediately. Press `y` and it will automatically use the `mpm-input-rXXXXy.txt` file included in the repository.*

4. **Authenticate:**
Once installed, launch MATLAB from your host desktop application grid or via the terminal wrapper. MATLAB will open your host web browser automatically via the `xdg-open` bridge. Log in with your university/MathWorks credentials to activate your local session.

## Uninstalling

To remove the container and all host-side integration (`.desktop` entry, launcher wrapper, lockfile, and `mimeapps.list` URI associations), run:

```bash
./setup-matlab uninstall

```

You will be prompted before the script deletes the persistent container home (`~/.local/share/containers/distrobox-homes/astro`) and the MATLAB installation directory (`~/.local/share/containers/apps/matlab`).

## File Structure

* `setup-matlab`: The core deployment and uninstallation script. Handles dependencies, container creation, host browser bridging, auto-stop wrapper generation, and desktop integration.
* `mpm-input-rXXXXy.txt`: The configuration file dictating which products and toolboxes `mpm` will download. Safe to share publicly (contains no keys or personal data).

## Future Roadmap

* General Mission Analysis Tool (GMAT) container integration.
