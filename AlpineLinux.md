# Introduction – Alpine
MPD (Music Player Daemon) operates on Alpine as a background audio server that manages music playback, playlists, libraries, and audio outputs. It follows a client-server architecture, allowing multiple clients to control a single music daemon instance.

MPC (Music Player Client) is a lightweight command-line client used to control MPD. It enables users to manage playback, update libraries, create playlists, and configure outputs directly from the terminal.

On Alpine, MPD and MPC can be installed directly from the official repositories, ensuring compatibility, security updates, and long-term maintainability. This section covers installation, configuration, and Service Management Guide.

## Instalation

```
sudo apk add mpd pulseaudio pulseaudio-utils alsa-plugins-pulse neovim
```

## Configuration
Depending on your distribution and setup type (System-wide vs User-mode), the configuration file `mpd.conf` is typically located at:

```
mkdir /home/[user]/music
```

```
mkdir -p /home/[user]/.config/mpd/playlists
```

```
touch /home/[user]/.config/mpd/mpd.db
```
> change the [user] with your user in your pc

---

### Core Server Settings
Edit your `mpd.conf` to define where your music lives and how clients connect.

```
nvim /home/[user]/.config/mpd/mpd.conf
```

#### Music and Database
Specify the directories for your media library and metadata:
```
## create by null@2026

music_directory         "/home/[user]/music"
playlist_directory      "/home/[user]/.config/mpd/playlists"
log_file                "syslog"
pid_file                "/home/[user]/.config/mpd/mpd.pid"
state_file              "/home/[user]/.config/mpd/mpd.state"
sticker_file            "/home/[user]/.config/mpd/mpd.sticker"
#group                   "audio"
bind_to_address         "any"
port                    "6600"
log_level               "default"
auto_update             "yes"

database {
    plugin "simple"
    path "/home/[user]/music/.config/mpd/mpd.db"
}

audio_output {
    type            "pulse"
    name            "Pulse"
#   auto_format     "no"
#   auto_channels   "no"
#   auto_resample   "no"
}
```
> change the [user] with your user in your pc

## Service Management Guide

### OpenRC Distribution
*Applicable to: Alpine Linux*

Alpine Linux uses OpenRC. Services are managed using the rc-service and rc-update commands.

### 1. User Mode (Recommended)
This runs MPD under your user account. It starts when you log in and has direct access to your home directory audio.

#### Enable the service to start at login
```
sudo rc-update add mpd default
```

#### Start the service immediately
```
sudo rc-service mpd start
```

#### Check status
```
sudo rc-service mpd status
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
---