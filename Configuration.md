## MPD & MPC Configuration Guide

This page details the configuration required to link the **Music Player Daemon (MPD)** server with **MPC** clients across different Linux environments.

---

## Arch

### Configuration File Locations
Depending on your distribution and setup type (System-wide vs User-mode), the configuration file `mpd.conf` is typically located at:

```
mkdir /home/[user]/music
```

```
mkdir -p /home/[user]/.config/mpd/playlists
```

```
mkdir /home/[user]/.config/mpd/logs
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

## Alpine

### Configuration File Locations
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

## Debian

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


## Ubuntu

### Configuration File Locations
Depending on your distribution and setup type (System-wide vs User-mode), the configuration file `mpd.conf` is typically located at:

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
---
## Alma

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