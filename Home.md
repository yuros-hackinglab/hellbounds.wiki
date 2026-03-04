This documentation explains the implementation of **Music Player Daemon (MPD)** and **Music Player Client (MPC)** across the following Linux distributions:

1. [Arch Linux](https://github.com/yuros-hacklabs/hellbounds/wiki/ArchLinux)
2. [Alma Linux](https://github.com/yuros-hacklabs/hellbounds/wiki/AlmaLinux)
3. [Alpine Linux](https://github.com/yuros-hackinglab/hellbounds/wiki/AlpineLinux)
4. [Debian](https://github.com/yuros-hackinglab/hellbounds/wiki/Debian)
5. [Ubuntu](https://github.com/yuros-hackinglab/hellbounds/wiki/Ubuntu)

 Music Player Daemon (MPD) is an audio player that has a server-client architecture. MPD plays audio files, organizes playlists and maintains a music database, all while using very few resources. In order to interface with it.

- Managing the music database  
- Handling playlists  
- Processing and delivering audio output  
- Providing local and network-based control interfaces 

MPD does not provide a direct user interface. All interactions are performed through client applications.

mpc is a command-line client for the Music Player Daemon (MPD). It connects to a MPD and controls it according to commands and arguments passed to it.  It provides functionality such as:

- Play / Pause / Stop  
- Next / Previous track  
- Playlist management  
- Database updates  
- Volume control  

table of content
1. [Preparation](https://github.com/yuros-hacklabs/hellbounds/wiki/preparation)
2. [Configuration](https://github.com/yuros-hackinglab/hellbounds/wiki/Configuration)
3. [Services](https://github.com/yuros-hackinglab/hellbounds/wiki/Service)
