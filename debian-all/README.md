# Debian 13 post-installation guide

After installing Debian 13 (Trixie), this checklist walks through recommended
first steps for a desktop or laptop: updating the system, configuring
repositories, installing useful software, setting up hardware support and
security, and verifying the installation.

## Table of contents

- [Before you start](#before-you-start)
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
- [Tailor the next steps](#tailor-the-next-steps)
- [Suggested order](#suggested-order)

## Before you start

The network should already be working. The commands below use `sudo`. If the
installer set a root password and your account is not in the `sudo` group, add
it from a root shell, then log out and back in:

```bash
su -
usermod -aG sudo youruser
```

Replace `youruser` with your login name. After the new login, `groups` should
list `sudo`.

## Update your system

Open a terminal and update the package lists and installed packages. Review
the transaction before accepting it:

```bash
sudo apt update
sudo apt full-upgrade
```

Remove packages that were installed only as dependencies, then clean the local
package cache. Review the removal list before accepting it. `--purge` also
deletes leftover configuration files for those packages:

```bash
sudo apt autoremove --purge
sudo apt clean
```

Reboot if the kernel or other important system components were updated:

```bash
sudo reboot
```

## Configure Debian repositories

Debian separates packages into repository components:

- `main` — free and officially supported software.
- `contrib` — free software that depends on something outside `main`.
- `non-free` — software that does not meet the Debian Free Software Guidelines.
- `non-free-firmware` — proprietary firmware, often needed for Wi-Fi and
  graphics hardware.

A fresh Debian 13 installation writes one-line entries to
`/etc/apt/sources.list`. The default components are `main` and
`non-free-firmware`. For most desktops, add `contrib` and `non-free` as well.
The NVIDIA driver, in particular, comes from `non-free`.

See which source files you have:

```bash
ls /etc/apt/sources.list /etc/apt/sources.list.d/
```

Keep the mirror URIs that are already there. Add `contrib` and `non-free` on
every Debian suite: `trixie`, `trixie-updates`, and `trixie-security`. A
default mirror then looks like this:

```text
deb https://deb.debian.org/debian trixie main contrib non-free non-free-firmware
deb https://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware
deb https://deb.debian.org/debian trixie-updates main contrib non-free non-free-firmware
```

Give any `deb-src` lines the same component list. A commented `deb cdrom:` line
can stay as it is.

Edit that file with:

```bash
sudo nano /etc/apt/sources.list
```

`/etc/apt/sources.list.d/debian.sources` is the deb822 format. A new Debian 13
install does not create it. You get that file from `sudo apt modernize-sources`
(the old file is kept as `sources.list.bak`) or from an upgrade that followed
the release notes. In deb822, components live on a `Components:` line. Set
every Debian stanza, including security. This is the same default mirror in
that format:

```text
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp

Types: deb
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.pgp
```

`debian-archive-keyring.pgp` is the keyring path the Trixie release notes treat
as canonical. The `.gpg` name beside it is a compatibility symlink.

Keep one active copy of the Debian archive. With both `sources.list` and
`debian.sources` enabled, `apt update` sees each suite twice. Details are in
the release notes section
[Preparing APT sources files](https://www.debian.org/releases/trixie/release-notes/upgrading.en.html#preparing-apt-sources-files).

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
  7zip \
  build-essential \
  ca-certificates \
  gnupg \
  lsb-release \
  bash-completion \
  tree \
  rsync
```

On Debian 13, `7zip` provides the `7z` command. Some of these packages may
already be installed.

## Install firmware and hardware support

Install the firmware metapackage. It depends on the free and non-free firmware
collections:

```bash
sudo apt install -y firmware-linux
```

`firmware-linux` also recommends both CPU microcode packages. With apt's
default of installing recommended packages, they may already be present.
Confirm the CPU, and install the matching package if it is missing:

```bash
lscpu | grep -E 'Vendor ID|Model name'
```

Intel (`GenuineIntel`):

```bash
sudo apt install -y intel-microcode
```

AMD (`AuthenticAMD`):

```bash
sudo apt install -y amd64-microcode
```

Installing both microcode packages is harmless. The kernel loads the one that
matches the CPU.

Check your graphics hardware:

```bash
lspci | grep -Ei 'vga|3d|display'
```

- **Intel:** the kernel driver from the default install.
- **AMD:** the kernel driver and Mesa, already installed with the desktop.
- **NVIDIA:** the proprietary driver from `non-free` when you need it. The
  repository section has to include `non-free` first.

For NVIDIA, ask Debian which driver package matches the card:

```bash
sudo apt install -y nvidia-detect
nvidia-detect
```

Install the package name it prints. For current hardware that is usually
`nvidia-driver`:

```bash
sudo apt install -y nvidia-driver
sudo reboot
```

With Secure Boot enabled, the kernel will refuse an unsigned NVIDIA module.
Signing the module is covered on the
[Debian NVIDIA graphics drivers](https://wiki.debian.org/NvidiaGraphicsDrivers)
page.

## Enable a firewall

For a desktop, UFW is a simple way to manage firewall rules:

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

If you connect to this computer over SSH, install the OpenSSH server first.
That package ships the `OpenSSH` profile. Allow the profile before enabling
the firewall:

```bash
sudo apt install -y openssh-server
sudo ufw allow OpenSSH
```

Enable the firewall. UFW asks for confirmation because existing connections
can drop:

```bash
sudo ufw enable
sudo ufw status verbose
```

## Enable automatic security updates

A desktop install often has unattended upgrades enabled already. Install the
packages and turn the schedule on:

```bash
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure unattended-upgrades
```

Choose **Yes** when prompted. `dpkg-reconfigure` writes
`/etc/apt/apt.conf.d/20auto-upgrades`. The origins that get installed
automatically are set in `/etc/apt/apt.conf.d/50unattended-upgrades`. The
default is security updates. Point-release and other package updates still go
through the manual `apt full-upgrade` in [Update your system](#update-your-system).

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
  sysstat \
  needrestart
```

`lm-sensors` stays quiet until chip detection has been run once. The command
asks a series of questions; the default answer is the usual choice. It can
update `/etc/modules`:

```bash
sudo sensors-detect
```

Useful commands:

```bash
fastfetch
sensors
inxi -Fxxxz
lsblk -f
```

These tools help you understand your hardware, temperatures, storage, and
system configuration. `sudo needrestart` reports services and a kernel reboot
still pending after later upgrades.

## Configure backups

Set up backups while the system is still healthy.

Timeshift keeps system snapshots and excludes home directories by default, so
personal files need a second tool. Snapshots also stay on this machine until
you point them at another disk:

```bash
sudo apt install -y timeshift
```

For personal files, Déjà Dup is a simple graphical backup tool:

```bash
sudo apt install -y deja-dup
```

BorgBackup is the deduplicated option for archives on another disk or a remote
target:

```bash
sudo apt install -y borgbackup
```

Keep a copy of personal files on a separate disk or a remote location.
Snapshots on the same disk are one layer of recovery, alongside that copy.

## Improve laptop power management

Start with the desktop's own power settings. On MATE that is MATE Power
Management: lid-close behavior, screen dimming, suspend, and battery alerts.
GNOME and KDE use `power-profiles-daemon` for the same role.

Install TLP only when you want tuning beyond those settings. Stop the other
system power service first. If `power-profiles-daemon` is not installed, the
`disable` and `mask` commands report a missing unit; enable TLP anyway:

```bash
sudo apt install -y tlp
sudo systemctl disable --now power-profiles-daemon
sudo systemctl mask power-profiles-daemon
sudo systemctl enable --now tlp
sudo tlp-stat -s
```

To hand power control back to `power-profiles-daemon`:

```bash
sudo systemctl disable --now tlp
sudo systemctl mask tlp
sudo systemctl unmask power-profiles-daemon
sudo systemctl enable --now power-profiles-daemon
```

On MATE, stopping and masking TLP is enough. MATE Power Management starts with
the desktop session.

## Install multimedia support

Install the usual playback tools:

```bash
sudo apt install -y ffmpeg vlc
```

Further codec and font packages are listed on the
[Debian multimedia wiki](https://wiki.debian.org/Multimedia).

Check the running audio server before changing it:

```bash
pactl info
```

When `Server Name` contains `PipeWire`, the desktop is already using it. That
includes current MATE, GNOME, and KDE installs. When it does not, install the
PipeWire session:

```bash
sudo apt install -y \
  pipewire \
  wireplumber \
  pipewire-audio \
  pipewire-pulse
```

## Clean up and verify your installation

After the packages above are installed, update and clean up again. Review what
apt proposes to add or remove before accepting:

```bash
sudo apt update
sudo apt full-upgrade
sudo apt autoremove --purge
```

Check your Debian version, failed services, and free disk space:

```bash
cat /etc/debian_version
cat /etc/os-release
systemctl --failed
df -h
sudo needrestart
```

`needrestart` is installed with the diagnostic tools above. Also check the
[official Debian 13 errata](https://www.debian.org/releases/trixie/errata)
for known issues and updates.

## Tailor the next steps

The sections above are a general desktop checklist. From here on, the plan is
this machine: a **MATE laptop** used for **programming and development** and
for **authorized security learning**.

### MATE and laptop setup

- Use **MATE Power Management** for lid-close behavior, screen dimming,
  suspend, and battery alerts. Add TLP only when you need extra tuning, and
  follow [Improve laptop power management](#improve-laptop-power-management)
  so only one power service stays enabled.
- Enable automatic screen locking and use a strong login password. Full-disk
  encryption is selected in the installer, so turn it on if you reinstall.
- Keep regular backups, especially before development work or system changes.
  Pair Timeshift with a home-directory backup from
  [Configure backups](#configure-backups).

### Programming and development

The [essential software](#install-essential-software) list already includes
`build-essential`, `git`, `curl`, `wget`, and `ca-certificates`. Add the
language tools:

```bash
sudo apt install -y \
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
- Debian's `nodejs`, `npm`, `rustc`, and `cargo` track the stable release.
  When a project needs a newer toolchain, use that language's version manager
  and the project's lockfile.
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

Install KVM and virt-manager for that lab VM:

```bash
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients virt-manager
sudo usermod -aG libvirt "$USER"
```

Log out and back in so membership in the `libvirt` group applies. `virsh list
--all` should then connect. In virt-manager, attach training VMs to an isolated
or host-only network. The default NAT network can still reach the internet.
Keep the VM off a bridge onto a LAN that has devices you do not own.

## Suggested order

When you are not doing every section in one sitting, use this order:

1. Update Debian, and confirm your account can use `sudo`.
2. Confirm repository components, then firmware and graphics drivers.
3. Install essential terminal utilities and the development baseline.
4. Enable automatic security updates.
5. Configure the firewall. Allow OpenSSH first when you reach this machine
   over SSH.
6. Set up backups: system snapshots and a separate copy of home files.
7. Configure MATE power settings and screen lock.
8. Create an isolated VM for authorized security training.
