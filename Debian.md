# Introduction – Debian
MPD (Music Player Daemon) operates on Ubuntu as a background audio server that manages music playback, playlists, libraries, and audio outputs. It follows a client-server architecture, allowing multiple clients to control a single music daemon instance.

MPC (Music Player Client) is a lightweight command-line client used to control MPD. It enables users to manage playback, update libraries, create playlists, and configure outputs directly from the terminal.

On Ubuntu, MPD and MPC can be installed directly from the official repositories, ensuring compatibility, security updates, and long-term maintainability. This section covers installation, configuration, and Service Management Guide.

## Instalation
```
sudo apt update && sudo apt install mpd pipewire pipewire-pulse pipewire-alsa pipewire-jack wireplumber
```

## Configuration
### Configuration File Locations
Depending on your distribution and setup type (System-wide vs User-mode), the configuration file `mpd.conf` is typically located at:

```
mkdir /home/[user]/music
```

```
mkdir /home/[user]/.config/mpd/playlists
```

```
mkdir /home/[user]/.config/mpd/logs
```
> change the [user] with your user in your pc

---

### Core Server Settings
Edit your `mpd.conf` to define where your music lives and how clients connect.

```
nvim /home/[user]/mpd/mpd.conf
```

#### Music and Database
Specify the directories for your media library and metadata:
```
music_directory "/home/[user]/music"
playlist_directory "/home/[user]/.config/mpd/playlists"
db_file            "/home/[user]/.config/mpd/database"
log_file           "/home/[user]/.config/mpd/log"
pid_file           "/home/[user]/.config/mpd/pid"
state_file         "/home/[user]/.config/mpd/state"
sticker_file       "/home/[user]/.config/mpd/sticker.sql"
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
*Applicable to: Arch, Fedora, Debian, Ubuntu, AlmaLinux*

Most modern distros use Systemd. You can run MPD in two modes: **User Mode** (recommended for desktop) or **System Mode** (recommended for headless servers).

### User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Disable the service to start at login
```
sudo systemctl disable  mpd.socket
```

#### Enable the service immediately
```
sudo systemctl enable --user mpd.socket
```

#### Start the service immediately
```
sudo systemctl start --user mpd.socket
```

#### Enable the service sound
```
sudo systemctl --user --now enable pipewire pipewire-pulse wireplumber
```
---