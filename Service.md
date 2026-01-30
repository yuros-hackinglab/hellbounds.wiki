## Service Management Guide

This page explains how to enable, start, and manage the **MPD service** across different Linux distributions. This project supports both **Systemd** (Arch, Fedora, Debian, Ubuntu, Alma) and **OpenRC** (Alpine).

---

## Arch

### Systemd Distributions
*Applicable to: Arch, Fedora, Debian, Ubuntu, AlmaLinux*

Most modern distros use Systemd. You can run MPD in two modes: **User Mode** (recommended for desktop) or **System Mode** (recommended for headless servers).

### 1. User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Enable the service to start at login
```
systemctl --user enable mpd
```

#### Start the service immediately
```
systemctl --user start mpd
```

#### Check status
```
systemctl --user status mpd
```

#### Enable the service sound
```
systemctl --user --now enable pipewire pipewire-pulse wireplumber
```

### 2. System Mode
Runs as a global system service, usually under the `mpd` user.
```
sudo systemctl enable --now mpd
```

## Alpine

### OpenRC Distribution
*Applicable to: Alpine Linux*

Alpine Linux uses OpenRC. Services are managed using the rc-service and rc-update commands.

### 1. User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Enable the service to start at login
```
rc-update --user add mpd default
```

#### Start the service immediately
```
rc-service --user mpd start
```

#### Check status
```
rc-service --user mpd status
```

### 2. System Mode

#### Enable global
```
sudo rc-update add mpd default
```

#### Start global
```
sudo rc-service mpd start
```

## Debian

### Systemd Distributions
*Applicable to: Arch, Fedora, Debian, Ubuntu, AlmaLinux*

Most modern distros use Systemd. You can run MPD in two modes: **User Mode** (recommended for desktop) or **System Mode** (recommended for headless servers).

### 1. User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Enable the service to start at login
```
systemctl --user enable mpd
```

#### Start the service immediately
```
systemctl --user start mpd
```

#### Check status
```
systemctl --user status mpd
```

#### Enable the service sound
```
systemctl --user --now enable pipewire pipewire-pulse wireplumber
```

### 2. System Mode
Runs as a global system service, usually under the `mpd` user.
```
sudo systemctl enable --now mpd
```

## Ubuntu

### Systemd Distributions
*Applicable to: Arch, Fedora, Debian, Ubuntu, AlmaLinux*

Most modern distros use Systemd. You can run MPD in two modes: **User Mode** (recommended for desktop) or **System Mode** (recommended for headless servers).

### 1. User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Disable the service to start at login
```
sudo systemctl disable  mpd.socket
```

#### Enable the service immediately
```
systemctl enable --user mpd.socket
```

#### Start the service immediately
```
systemctl start --user mpd.socket
```

#### Enable the service sound
```
systemctl --user --now enable pipewire pipewire-pulse wireplumber
```

### 2. System Mode
Runs as a global system service, usually under the `mpd` user.
```
sudo systemctl enable --now mpd
```
---
## Alma

### Systemd Distributions
*Applicable to: Arch, Fedora, Debian, Ubuntu, AlmaLinux*

Most modern distros use Systemd. You can run MPD in two modes: **User Mode** (recommended for desktop) or **System Mode** (recommended for headless servers).

### 1. User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Disable the service to start at login
```
sudo systemctl disable  mpd.socket
```

#### Enable the service immediately
```
systemctl enable --user mpd.socket
```

#### Start the service immediately
```
systemctl start --user mpd.socket
```

#### Enable the service sound
```
systemctl --user --now enable pipewire wireplumber
```

### 2. System Mode
Runs as a global system service, usually under the `mpd` user.
```
sudo systemctl enable --now mpd
```