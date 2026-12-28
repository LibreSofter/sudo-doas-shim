# sudo-doas-shim
A pacman package that conflicts with sudo to prevent its installation and symlinks sudo to doas

## Installation Instructions

1. Install `opendoas` and configure `/etc/doas.conf` (e.g., `permit persist :wheel`):
   ```bash
   sudo pacman -S opendoas
   ```

2. Configure `makepkg` to use `doas` by adding the following line to `/etc/makepkg.conf`:
   ```bash
   echo 'PACMAN_AUTH=(doas)' | sudo tee -a /etc/makepkg.conf
   ```
   *(Tip: To keep your configuration file clean, it is better to manually open `/etc/makepkg.conf`, find the existing `#PACMAN_AUTH=()` line, uncomment it by removing `#`, and put `doas` inside the parentheses so it looks like `PACMAN_AUTH=(doas)`).*

3. Clone the repository, build, and install the package:
   ```bash
   git clone https://github.com/LibreSofter/sudo-doas-shim.git
   cd sudo-doas-shim
   makepkg -si
   ```

   ```

