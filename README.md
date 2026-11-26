# MATLAB (R2026b) on NixOS via Distrobox

Declarative, isolated setup for running **MATLAB R2026b** inside an Ubuntu 24.04 Distrobox container (`astro`) on a NixOS host with NVIDIA GPU acceleration, native Wayland rendering, dark theme integration, MATLAB Drive synchronization, and host browser link forwarding.

---

## Architecture & Directory Layout

All stateful data is stored under `~/.local/share/containers/` so MATLAB binaries and MathWorks credentials persist across container rebuilds and NixOS generations:

| Host Path | Container Path | Purpose |
| :--- | :--- | :--- |
| `~/.local/share/containers/distrobox-homes/astro/` | `$HOME` | Isolated container home (MathWorks ServiceHost, licenses, MATLAB preferences, GTK dark theme configs) |
| `~/.local/share/containers/apps/matlab/R2026b/` | `/opt/apps/matlab/R2026b` | MATLAB installation directory (survives container removal/recreation) |
| `~/.local/share/containers/apps/matlab/matlab-launcher` | — | Host wrapper script managing environment sanitization, `MATLABConnector`, and container lifecycle |
| `~/.local/share/applications/astro-matlab.desktop` | — | Desktop entry (**MATLAB (Astro)**) and local file MIME associations (`.m`, `.mat`, `.slx`) |

---

## Features & Integration Scope

* **Hardware-Accelerated Wayland UI & Dark Mode:** Configures `--nvidia` passthrough, `GDK_BACKEND=wayland,x11`, `QT_QPA_PLATFORM="wayland;xcb"`, Adwaita Dark GTK3/GTK4 themes, and Chromium Embedded Framework (CEF) dark mode flags (`--force-dark-mode --enable-features=WebUIDarkMode`).
* **MATLAB → Host Browser Forwarding:** Installs `/usr/local/bin/matlab-browser` (linked to `/usr/bin/xdg-open`) inside `astro` to strip MATLAB's bundled `LD_LIBRARY_PATH` and delegate authentication/documentation links to your NixOS host browser via `xdg-desktop-portal` (with automatic fallback to `/run/current-system/sw/bin/firefox`).
* **MATLAB Drive Background Sync:** Automatically wraps and starts `MATLABConnector` in the background on launch when not already active.
* **Automatic Container Shutdown:** An `EXIT` trap (`flock`-guarded) checks for remaining `MATLAB` or `MATLABWindow` processes when a session closes and runs `distrobox stop -Y astro` once the last window exits.
* **Local File & Directory Opening:** Supports launching directly into a project folder (`-sd`) or opening `.m`, `.slx`, and `.mat` files (`uiopen`) from your file manager or terminal.
* **Browser → MATLAB URI Links Excluded:** Custom protocol handlers (`mw-matlab://`, `matlab://`) are intentionally omitted to avoid ServiceHost `LD_LIBRARY_PATH` conflicts and deprecated OpenGL startup flags. Access MathWorks cloud files through local **MATLAB Drive** sync instead.

---

## Prerequisites (NixOS Host)

Ensure your NixOS configuration provides:

* **Container Runtime & Distrobox:** `distrobox` and `podman` (or `docker`)
* **NVIDIA Container Support:** `hardware.nvidia-container-toolkit.enable = true`
* **Desktop Portal:** `xdg.portal.enable = true` (for forwarding links from MATLAB to Firefox)

---

## Installation

1. **Prepare your `mpm` input file (optional, for automated install):**
   Place `mpm-input-r2026b.txt` in the same directory as `setup-matlab`. The script will automatically copy it into the container home and set `destinationFolder=/opt/apps/matlab/R2026b`.

2. **Run the setup script:**
   ```bash
   chmod +x setup-matlab
   ./setup-matlab
   ```
   When prompted (`Do you want to run mpm install now? [y/N]:`), enter `y` to install MATLAB via `mpm`, or `n` if `/opt/apps/matlab/R2026b` is already populated.

3. **Sign in & activate:**
   Launch **MATLAB (Astro)** from your application launcher. Sign-in redirects open in your host Firefox browser and return automatically to MATLAB.

---

## Usage

* **Application Launcher:** Search for **MATLAB (Astro)** in your desktop launcher.
* **Terminal (Desktop):**
  ```bash
  ~/.local/share/containers/apps/matlab/matlab-launcher
  ```
* **Open a specific working directory:**
  ```bash
  ~/.local/share/containers/apps/matlab/matlab-launcher /path/to/project
  ```
* **Open a specific file (`.m`, `.slx`, `.mat`):**
  ```bash
  ~/.local/share/containers/apps/matlab/matlab-launcher /path/to/script.m
  ```

---

## Maintenance & Uninstallation

* **Add Toolboxes Later:**
  ```bash
  distrobox enter astro -- sudo /usr/local/bin/mpm install \
    --release=R2026b \
    --destination=/opt/apps/matlab/R2026b \
    --products="Simulink Aerospace_Toolbox Control_System_Toolbox"
  ```

* **Rebuild Container Without Re-downloading MATLAB:**
  ```bash
  distrobox stop -Y astro && distrobox rm -f astro
  ./setup-matlab   # Answer 'n' at the mpm prompt to reuse existing binaries
  ```

* **Uninstall:**
  ```bash
  ./setup-matlab uninstall
  ```
  Removes the `astro` Distrobox container, host `.desktop` entry, launcher script, and MIME associations, then prompts `[y/N]` before deleting `~/.local/share/containers/distrobox-homes/astro` and `~/.local/share/containers/apps/matlab`.
