# Introduction – Arch
MPD (Music Player Daemon) operates on Alma as a background audio server that manages music playback, playlists, libraries, and audio outputs. It follows a client-server architecture, allowing multiple clients to control a single music daemon instance.

MPC (Music Player Client) is a lightweight command-line client used to control MPD. It enables users to manage playback, update libraries, create playlists, and configure outputs directly from the terminal.

On Alma, MPD and MPC can be installed directly from the official repositories, ensuring compatibility, security updates, and long-term maintainability. This section covers installation, configuration, and Service Management Guide.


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

## Instalation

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

## Configuration
### Configuration File Locations
Depending on your distribution and setup type (System-wide vs User-mode), the configuration file `mpd.conf` is typically located at:

```
mkdir /home/[user]/music
```

```
mkdir /home/[user]/music
```

```
mkdir -p  /home/[user]/.mpd/playlists
```
```
touch /home/[user]/.mpd/{mpd.db,mpd.log,mpd.pid,mpdstate}
```

> change the [user] with your user in your pc

---

### Core Server Settings
Edit your `mpd.conf` to define where your music lives and how clients connect.

```
nvim /home/[user]/.mpd/mpd.conf
```

#### Music and Database
Specify the directories for your media library and metadata:
```
music_directory	  "/home/[user]/music"
playlist_directory "/home/[user]/.mpd/playlists"   # Cannot use ~/
db_file            "/home/[user]/.mpd/mpd.db"
log_file           "/home/[user]/.mpd/mpd.log"
pid_file           "/home/[user]/.mpd/mpd.pid"
state_file         "/home/[user]/.mpd/mpdstate"
bind_to_address    "any"
port               "6600"

audio_output {
        type            "pipewire"
        name            "PipeWire Sound Server"
}

```
> change the [user] with your user in your pc

## Service Management Guide

### Systemd Distributions
Most modern distros use Systemd. You can run MPD in two modes: **User Mode** (recommended for desktop) or **System Mode** (recommended for headless servers).

### User Mode (Recommended)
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
---