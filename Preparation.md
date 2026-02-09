# Multi-Distro Music Server (MPD/MPC)
Welcome to the documentation for our universal MPD server project. This design allows for a lightweight, centralized music server accessible by any MPC-compatible client.

## Features
- **Cross-Distro Compatibility**: Native support for major Linux families (Pacman, APT, DNF, APK).
- **Client-Server Separation**: Host your music on one machine and control it from any client.
- **Low Footprint**: Optimized for both high-end servers and minimal environments like Alpine.

## Pra-Installation

### Alma

```
sudo dnf config-manager --set-enabled crd
```

```
sudo dnf upgrade almalinux-release
```

```
sudo dnf clean all
```

## Installation

### Arch
```
sudo pacman -Syu  mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```

### Alpine
```
sudo apk add mpd pulseaudio pulseaudio-utils alsa-plugins-pulse neovim
```

### Debian
```
sudo apt update && sudo apt install mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```

### Ubuntu
```
apt update && apt install mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```
### Alma

```
sudo dnf  update &&  sudo dnf  install epel-release
```
```
sudo dnf install distribution-gpg-keys
```
```
sudo rpmkeys --import /usr/share/distribution-gpg-keys/rpmfusion/RPM-GPG-KEY-rpmfusion-free-el-$(rpm -E %rhel)
```
```
gpg --show-keys --with-fingerprint /usr/share/distribution-gpg-keys/rpmfusion/RPM-GPG-KEY-rpmfusion-free-el-$(rpm -E %rhel)
```
```
sudo dnf --setopt=localpkg_gpgcheck=1 install  https://mirrors.rpmfusion.org/free/el/rpmfusion-free-release-$(rpm -E %rhel).noarch.rpm
```

```
sudo dnf update && sudo dnf  install mpd pipewire pipewire-alsa pipewire-pulseaudio wireplumber
```