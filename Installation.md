# Detailed Installation Instructions
Below are detailed steps to successfully install and configure MovieGnomes.

## 1. Preparing for Installation
Below are the prerequisites for all components of MovieGnomes.  What components are actually selected
during installation will determine which are necessary.  The component(s) that require each prerequisite are noted in parenthesis.

### a) A Host machine *(all components)*
A place to run the VMware machine is mandatory.  This would most often be a Windows PC, but the VM can easily be run on another operating system. Setting up a server OS as a host is beyond the scope of this document.
>NOTE: The term "_host_" used throughout this Wiki refers to the primary machine that is running the VMware Workstation Player application.  

### b) Media library locations *(all components)*
This is the most important requirement.  As the entire point of the 'Gnomes is to manage your media, you first need a place to store that media (movies, TV, and music).  If you already have a NAS (e.g. [QNAP](https://www.qnap.com/ "QNAP homepage"), [Synology](https://www.synology.com/ "Synology homepage"), [Drobo](https://www.drobo.com/ "Drobo homepage"), etc.), that is ideal.  However, you can also use your host computer.  
You must create a Windows (aka CIFS or SMB) file share on your NAS or host machine.  To conserve resources and allow speedier file moves (e.g. hard links) the 'Gnomes auto installer only supports one share for all media with separate sub-directories for each media type (e.g movies, tv, and music)
  - EX: `\\my_nas\media\`)

This installation will prompt for the names of each subdirectory, but will default to `movies`, `tv`, and `music`.
>**NOTE:** Having multiple share locations is possible, but is not supported by the installer. Manual configuration after install is necessary.

>**NOTE:** See [Microsoft's support pages](https://support.microsoft.com/en-us/help/4092694/windows-10-file-sharing-over-a-network "File sharing over a network in Windows 10") for details on sharing files from your host Windows machine.

### c) A [Newshosting](https://www.newshosting.com/) account *(SABnzbd)*
Newshosting is the recommended and tested Usenet service.  You need a paid account with a login and password.  Other Usenet services may be used, but are not supported by the installer.

### d) An [NZBgeek](https://nzbgeek.info/) account *(Radarr, Sonarr, & Lidarr)*
NZBGeek is the recommended and tested NZB indexer.  You need a paid account with a login and password.  Other indexer services may be used, but are not supported by the installer.

### e) A [GingaDADDY](https://www.gingadaddy.com/) account *(Sonarr)*
GingaDADDY is also an NZB indexer, but is only used to find TV shows.  You need an account with a login and password.

### f) An [IMDB](https://www.imdb.com/) account *(Radarr)*
IMDB is used to add any movies from your Watchlist to your media library.  You need the ID to your watchlist.  This can 
be derived from the URL in your browser address bar when viewing your Watchlist.  
#### Example
If the full URL is `https://www.imdb.com/user/ur0123456/watchlist?ref_=nv_usr_wl_all_0`  
Then the Watchlist ID is `ur0123456`

### g) A [Subscene](https://subscene.com/) account *(Bazarr)*
Subscene is used to download missing subtitles for your movie and TV shows. You need an account with a login and password.

### h) An [Opensubtitles](https://www.opensubtitles.org/) account *(Bazarr)*
Opensubtitles is also used to download missing subtitles for your movie and TV shows. You need an account with a login and password.

### i) A [shared Kodi database](https://kodi.wiki/view/MySQL/Setting_up_Kodi) *(Kodi)*
A SQL database is used by Kodi to store your media information once and share it among multiple Kodi installations (i.e. multiple Amazon FireSticks, NVidia Sheilds, etc.).  If you don't already have a database, you can install MariaDB.  If you are a Kodi user already, you *want* a shared database.
>**NOTE:** If you use another library manager, such as Plex, it may be connected to the MovieGnomes components.  This must be configured after installation.

## 2. Installing VMware Workstation Player
Download and install the [VMware Workstation Player](https://www.vmware.com/go/getplayer-win) *(tested with v15.5)*.
>**NOTE:** If you had/have Hyper-V or Windows Sandbox installed, you'll need to
>[disable Windows Device Credential Guard](https://communities.vmware.com/thread/604906 "VMware community page")
>for VMware Player to function properly. This is a known incompatibility between VMware Player and Hyper-V components.

## 3. Downloading and Unzipping MovieGnomes
Download [MovieGnomes_VMX.zip](https://github.com/TheCaptain989/moviegnomes/releases/). Unzip it to your VMware Player virtual machine directory.  
By default, this is `C:\Users\<username>\Documents\Virtual Machines`, but may be anywhere.  You need at least 100GB of free hard drive space in this location.  
You can unzip this file by right clicking on the downloaded file and choosing **Extract All...***
#### Example
**Extract All...** to `C:\Users\bsmith\Documents\Virtual Machines`

## 4. Running the Virtual Machine
In Windows, press Window+R on your keyboard, and  type:  
   `"C:\Program Files (x86)\VMware\VMware Player\vmplayer.exe" "<virtual_machine_path>\MovieGnomes\MovieGnomes.vmx"`  
Replace the <virtual_machine_path> with the location above that you unzipped MovieGnomes to.  
Alternately, you may launch the VMware Player GUI and choose *Player* > *File* > *Open* from the menus and select the `MovieGnomes.vmx` file.
The virtual machine should start booting immediately.
#### Example
`"C:\Program Files (x86)\VMware\VMware Player\vmplayer.exe" "C:\Users\bsmith\Documents\Virtual Machines\MovieGnomes\MovieGnomes.vmx"`  
The provided virtual machine is configured with the following resources:
- 2 CPUs
- 4GB RAM
- 100GB hard drive
- Bridged network adapter
>**NOTE:** The above resources are adequate for most installations.  If you experience difficulty, you may manually create a virtual machine using the VMware Player application and choose another configuration. You must chose the `moviegnomes-x.x.iso` file from the provided MovieGnomes ZIP file as the boot media.

## 5. MovieGnomes Installation
After a 5 second countdown, the graphical automated Debian ISO should boot and you should be presented with the screen below. Follow the on-screen instructions from this point to complete the installation. More details are below, and there is some duplication with the on-screen instructions.
>**NOTE:** This is a fully featured Debian installation CD.  There are multiple installation options, including text based, manual, expert, and visually impaired installation options.  If you press a key in the first 5 seconds you may choose one of these other options.  
>If the Debian installation fails for any reason, you may need to choose the manual or text based installation.

![moviegnomes_install](https://user-images.githubusercontent.com/11523885/158080615-631e070a-dab4-42f9-a035-212e6b986842.png)

### Components
The following components are included with MovieGnomes and may be chosen during install.  The default components are marked with an asterisk (\*)
- [SABnzbd](https://sabnzbd.org/)\* - Usenet downloader. Used by Radarr, Sonarr, and Lidarr to download NZB files.
- [Radarr](https://radarr.video/)\* - Movie manager. Grabs NZB files, sends to SABnzbd, and imports completed movies.
- [Sonarr](https://sonarr.tv/)\* - TV show manager. Grabs NZB files, sends to SABnzbd, and imports completed TV episodes.
- [Bazarr](https://www.bazarr.media/)\* - Subtitle manager. Bazarr monitors Radarr and/or Sonarr and directly downloads missing subtitles.
- [Lidarr](https://lidarr.audio/)\* - Music manager. Grabs NZB files, sends to SABnzbd, and imports complete music files.
- [Kodi](https://kodi.tv/)\* - Media library manager. Updates your shared media database with added and removed files.
- [MariaDB](https://mariadb.org/) - SQL database used by Kodi. You may also use an existing database.
>**NOTE:** The version of Kodi included here is a "headless" install.  This means that it is not designed to connect to a  television or receiver and actually play any media, which is normally Kodi's main purpose. It is here only to update your media database. If you don't have or don't want a shared media database, Kodi is unnecessary.

More information about SQL can be found in the [FAQ](./FAQ#do-i-have-to-have-a-sql-database).

### Docker Containers
The above components (except for MariaDB) are delivered via Docker containers. Docker was chosen because this makes the installation simple, each component is easily upgradeable, and the configurations portable. The specific containers included here are:
- [linuxserver/sabnzbd](https://hub.docker.com/r/linuxserver/sabnzbd)
- [linuxserver/radarr](https://hub.docker.com/r/linuxserver/radarr) - Includes my [striptracks.sh](https://github.com/TheCaptain989/radarr-striptracks) script
- [linuxserver/sonarr](https://hub.docker.com/r/linuxserver/sonarr) - Includes my [striptracks.sh](https://github.com/TheCaptain989/radarr-striptracks) script
- [linuxserver/bazarr](https://hub.docker.com/r/linuxserver/bazarr)
- [linuxserver/lidarr](https://hub.docker.com/r/linuxserver/lidarr) - Includes my [flac2mp3.sh](https://github.com/TheCaptain989/lidarr-flac2mp3) script
- [matthuisman/kodi-headless](https://hub.docker.com/r/matthuisman/kodi-headless)

### Installation Notes
#### File Share Paths
When entering your file share into the installation dialogues, be sure to use Linux path format.  
For example, if your media share is `\\my_nas\media\`  
You would type the following into the video library path prompt: `smb://my_nas/media/`

## 6. Wait
The total installation takes about 15 minutes to complete on a fast internet connection. Connections slower than 10Mbps may take much longer.  After you see the graphical Gnome screen, wait an additional 10 minutes for the Docker container installations to complete.
>**NOTE:** The installation time is strongly dependent upon the speed of your internet connection.  The installation is a Debian CD with minimal components required to boot and connect to the Internet, where all additional components are downloaded from. This ensures up-to-date components and keeps the installation media size to a minimum.  
#### Order of Installation
See the [Troubleshooting](./Troubleshooting "Troubleshooting wiki") section for details about the order the components are installed in.

## 7. Accessing The Portals
After installation, visit the portals to see if everything successfully completed. Click on each link below in turn and make sure the portal loads and that no errors are displayed.  
>**NOTE:** See the [Troubleshooting](./Troubleshooting "Troubleshooting wiki") section if you are unable to access some or all portals.

*Primary portals:*
Tool | Access URL | Description
--- | --- | ---
Radarr | http://moviegnomes:7878/ | *Movie management*
Sonarr | http://moviegnomes:8989/ | *TV show management*
Lidarr | http://moviegnomes:8686/ | *Music management*
Bazarr | http://moviegnomes:6767/ | *Subtitle management*

*Other portals:*
Tool | Access URL | Description
--- | --- | ---
SABnzbd | http://moviegnomes:8080/ | *NNTP client*
Kodi-headless | http://moviegnomes:8085/ | *Media manager*
Webmin | https://moviegnomes:10000/ \**Requires a [login](./Installation#default-webmin-login)* | *OS management*

### Validating the Installation
There are a lot of inter-container connections setup during installation. It is therefore strongly recommended that each of these be tested, as detailed in the [Validating the Install](./Validating-the-Install "Validating the Install wiki") section.

### Default Webmin login
Below are the Linux users created during installation.  
>**NOTE:** It is recommended that you change these passwords after installation.

Username | Password
--- | ---
user | uletmein
root | myr00tpass
