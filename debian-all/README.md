# Debian 13 post-installation guide

After installing Debian 13 (Trixie), this checklist walks through recommended
first steps for a desktop or laptop: updating the system, configuring
repositories, installing useful software, setting up hardware support and
security, and verifying the installation.

## Table of contents

- [Update your system](#update-your-system)
- [Configure Debian repositories](#configure-debian-repositories)
- [Install essential software](#install-essential-software)
- [Install firmware and hardware support](#install-firmware-and-hardware-support)
- [Enable a firewall](#enable-a-firewall)
- [Enable automatic security updates](#enable-automatic-security-updates)
- [Configure system information and monitoring](#configure-system-information-and-monitoring)
- [Configure backups](#configure-backups)
- [Improve laptop power management](#improve-laptop-power-management)
- [Install multimedia support](#install-multimedia-support)
- [Clean up and verify your installation](#clean-up-and-verify-your-installation)
- [Recommended priorities](#recommended-priorities)
- [Tailor the next steps](#tailor-the-next-steps)

## Update your system

Open a terminal and update the package lists and installed packages:

```bash
sudo apt update
sudo apt full-upgrade -y
```

Remove unnecessary packages and clean the local package cache:

```bash
sudo apt autoremove --purge -y
sudo apt clean
```

Reboot if the kernel or other important system components were updated:

```bash
sudo reboot
```

## Configure Debian repositories

Debian separates packages into repository components:

- `main` — free and officially supported software.
- `contrib` — free software that depends on non-free software.
- `non-free` — non-free software.
- `non-free-firmware` — proprietary firmware, often needed for Wi-Fi and
  graphics hardware.

For most desktop users, enabling all four is practical. Check your repository
configuration:

```bash
sudo nano /etc/apt/sources.list
```

On a standard Debian 13 installation using deb822 sources, you may instead need
to edit:

```bash
sudo nano /etc/apt/sources.list.d/debian.sources
```

Make sure the `Components:` line includes:

```text
Components: main contrib non-free non-free-firmware
```

Then update the package lists:

```bash
sudo apt update
```

## Install essential software

These tools are useful for almost any Debian installation:

```bash
sudo apt install -y \
  curl \
  wget \
  git \
  vim \
  nano \
  htop \
  btop \
  unzip \
  zip \
  p7zip-full \
  build-essential \
  ca-certificates \
  gnupg \
  software-properties-common \
  apt-transport-https \
  lsb-release \
  bash-completion \
  tree \
  rsync
```

Some packages may already be installed; that's fine.

## Install firmware and hardware support

If you're using a laptop or desktop, make sure your hardware works correctly.

Install firmware:

```bash
sudo apt install -y firmware-linux firmware-linux-nonfree
```

For Intel or AMD microcode, install the package for your processor:

```bash
sudo apt install -y intel-microcode
```

Or, for AMD:

```bash
sudo apt install -y amd64-microcode
```

For graphics drivers, the choice depends on your hardware:

- **Intel:** usually works with the default kernel drivers.
- **AMD:** usually works with the default kernel drivers and Mesa.
- **NVIDIA:** install the appropriate proprietary driver if needed.

Check your graphics hardware:

```bash
lspci | grep -Ei 'vga|3d|display'
```

## Enable a firewall

For a desktop, UFW is a simple way to manage firewall rules. If you use SSH to
connect to this computer, allow SSH **before** enabling the firewall:

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
```

Check the firewall status:

```bash
sudo ufw status verbose
```

## Enable automatic security updates

Install unattended upgrades:

```bash
sudo apt install unattended-upgrades apt-listchanges
```

Enable automatic updates:

```bash
sudo dpkg-reconfigure unattended-upgrades
```

Choose **Yes** when prompted. This helps keep your system protected without
having to manually install every security update.

## Configure system information and monitoring

Install some useful diagnostic tools:

```bash
sudo apt install -y \
  fastfetch \
  lm-sensors \
  smartmontools \
  nvme-cli \
  inxi \
  lsof \
  sysstat
```

Useful commands:

```bash
fastfetch
sensors
inxi -Fxxxz
lsblk -f
```

These tools help you understand your hardware, temperatures, storage, and
system configuration.

## Configure backups

Don't wait until something goes wrong. Some useful backup tools include:

- **Timeshift** — system snapshots.
- **Déjà Dup** — simple personal file backups.
- **BorgBackup** — advanced deduplicated backups.

For example, to install Timeshift:

```bash
sudo apt install timeshift
```

System snapshots are not a substitute for backups on a separate disk or remote
location.

## Improve laptop power management

For laptops, install TLP:

```bash
sudo apt install tlp
sudo systemctl enable --now tlp
```

Check its status:

```bash
sudo tlp-stat -s
```

You can also use `power-profiles-daemon` if you prefer desktop-integrated power
profiles. Avoid running competing power-management services simultaneously.

## Install multimedia support

For audio, video, and common multimedia formats:

```bash
sudo apt install -y \
  ffmpeg \
  vlc \
  pipewire \
  wireplumber \
  pipewire-audio \
  pipewire-pulse
```

If you're using GNOME or KDE, check whether PipeWire is already configured
before changing your audio setup.

## Clean up and verify your installation

Update and clean up packages:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt autoremove --purge -y
```

Check your Debian version:

```bash
cat /etc/debian_version
cat /etc/os-release
```

Check for failed system services and available disk space:

```bash
systemctl --failed
df -h
```

Also check the [official Debian 13 errata](https://www.debian.org/releases/trixie/errata)
for known issues and updates.

## Recommended priorities

If you don't want to do everything immediately, prioritize these steps:

1. Update Debian.
2. Configure firmware and graphics drivers.
3. Install essential terminal utilities.
4. Enable automatic security updates.
5. Configure a firewall.
6. Set up backups.
7. Install your preferred applications.
8. Customize your desktop environment.

## Tailor the next steps

Based on your setup — a **MATE laptop** for **authorized security learning**
and **programming and development** — these are the most useful next steps.

### MATE and laptop setup

- Use **MATE Power Management** to configure lid-close behavior, screen
  dimming, suspend, and battery alerts.
- Keep just one battery/power tuning service enabled. Debian's desktop power
  settings are a good starting point; use TLP only if you need additional
  tuning, and avoid running it alongside another service that manages the same
  power settings.
- Enable automatic screen locking and use a strong login password. If you
  reinstall Debian, consider enabling full-disk encryption in the installer.
- Keep regular backups, especially before development work or system changes.

### Programming and development

Install a practical baseline for common development work:

```bash
sudo apt install -y \
  build-essential \
  git \
  curl \
  wget \
  ca-certificates \
  pkg-config \
  python3 \
  python3-venv \
  pipx \
  rustc \
  cargo \
  nodejs \
  npm \
  shellcheck
```

- Use Git for version control and keep separate repositories for your projects.
- Use a Python virtual environment per project rather than installing project
  dependencies globally.
- Keep language toolchains and project dependencies updated; use each
  project's documented setup and lock files for reproducible builds.
- Add an editor or IDE that fits your workflow, such as VS Code, and install
  extensions only from sources you trust.

### Security learning and practice

- Focus on defensive fundamentals first: Linux permissions, networking
  concepts, secure coding, patching, and reading system logs.
- Practice only on systems you own or have explicit permission to assess. For
  hands-on exercises, use intentionally vulnerable training applications in a
  local virtual machine or isolated lab network; do not expose them to the
  public internet.
- Keep security experiments in a separate, disposable VM with snapshots.
  Prefer a host-only or otherwise isolated network, and do not bridge a
  vulnerable lab machine onto a network containing devices you do not own.
- Treat packet captures, logs, and test data as potentially sensitive. Avoid
  collecting other people's traffic or credentials.
- Keep your everyday Debian installation stable; use a dedicated lab VM for
  specialized security tools instead of turning the laptop into an
  always-on testing environment.

### Suggested order

1. Finish system updates, firmware setup, automatic security updates, and
   backups.
2. Configure MATE's power and screen-lock settings.
3. Install your development baseline and set up Git.
4. Create an isolated VM for authorized security training.

