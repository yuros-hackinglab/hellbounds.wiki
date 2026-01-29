# Multi-Distro Music Server (MPD/MPC)
Welcome to the documentation for our universal MPD server project. This design allows for a lightweight, centralized music server accessible by any MPC-compatible client.

## Features
- **Cross-Distro Compatibility**: Native support for major Linux families (Pacman, APT, DNF, APK).
- **Client-Server Separation**: Host your music on one machine and control it from any client.
- **Low Footprint**: Optimized for both high-end servers and minimal environments like Alpine.

## Installation

### Arch
```
sudo pacman -Syu  mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```

### Alpine
```
sudo apk add mpd pulseaudio pulseaudio-utils alsa-plugins-pulse
```

### Debian
```
apt update && apt install mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```

### Ubuntu
```
apt update && apt install mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```