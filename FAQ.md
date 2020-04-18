* [Exactly what are 'Movie Gnomes'?](./FAQ#exactly-what-are-movie-gnomes)
* [Do I have to use VMware?](./FAQ#do-i-have-to-use-vmware)
* [Do I have to use Debian?](./FAQ#do-i-have-to-use-debian)
* [Do I have to use Kodi?](./FAQ#do-i-have-to-use-kodi)
* [Do I have to have a SQL database?](./FAQ#do-i-have-to-have-a-sql-database)
* [Do I have to use *(blank)* service?](./FAQ#do-i-have-to-use-blank-service)
* [Okay, I installed it.  Now what?](./FAQ#okay-i-installed-it--now-what)
* [Docker on Linux on VMware on Windows. Are you *crazy*?](./FAQ#docker-on-linux-on-vmware-on-windows-are-you-crazy)
* [The Debian ISO is outdated. How do I download a new one?](./FAQ#the-debian-iso-is-outdated-how-do-i-download-a-new-one)
* [Do I *really* need to reorganize my movies?](./FAQ#do-i-really-need-to-reorganize-my-movies)
* [I don't like the way *(blank)* is configured.](./FAQ#i-dont-like-the-way-blank-is-configured)
* [What this is NOT!](./FAQ#what-this-is-not)

### Exactly what are 'Movie Gnomes'?
This is a customized Debian 10.3 Linux that includes Docker containers for several popular community
media library tools. The Linux OS is configured to be self-maintaining.  It should require no regular manual maintenance.

The Docker containers are downloaded at installation time to ensure the latest versions. They are configured with inter-linking APIs and in a way that makes things easy to maintain, and they are self-updating.

The ZIP archive contains a VMware template configured with the minimum recommended resources to run the OS and all containers and the boot CD image (e.g. .ISO).

>**NOTE:** No "black level" changes were made to anything.  No source code was installed in Debian, only packages from known repositories are downloaded and installed.  The containers themselves are left untouched.  There is some database editing, but it was coded in such as way as to try to be as compatible and future proof as possible.  Even the latest version of a badly needed Kodi add-on is downloaded live.

### Do I have to use VMware?
No. The ISO should mount and boot in any virtualization hypervisor environment.

### Do I have to use Debian?
Not necessarily.  If you prefer another Linux distro, feel free to download the preseeds and script files and customize your own installation CD.  Though untested, I expect Ubuntu should work with very few script changes.  Other distros may require extensive script editing.

>**NOTE:** You never have to touch Linux to use Movie Gnomes. It just serves as the substrate upon which everything runs.

### Do I have to use Kodi?
No! If you have something else, simply don't install the Kodi container and add a configuration on the *Connect* tab in Radarr, Sonarr, and Lidarr for another connection of your choice, like Plex, for example.

### Do I have to have a SQL database?
No. However, if you use Kodi in a multi-device environment (e.g. on multiple Amazon Fire sticks) you really *really* should consider it. A MariaDB installation has been included as an optional component and can be selected during install.  
If you are not going to use a SQL database at all, do not install the kodi-headless container. It's only
purpose in life is to update that database.

### Do I have to use *(blank)* service?
Not at all. Are you subscribed to another news service? Add it and remove Newshosting. Have three other indexers? Add them.

### Okay, I installed it.  Now what?
If you have an existing media library, you should visit your Radarr, Sonarr, and Lidarr portals and bulk import your libraries.
**Be prepared for some change**, as renaming and reorganizing is almost certainly required.  If your library doesn't import, make sure to read the various [Setup Guide](https://github.com/Radarr/Radarr/wiki/Setup-Guide#folder-structure-and-root-folders
"Radarr Setup Guide - Folder Structure and Root Folders") wikis for each media management tool.

The most important thing is that each movie needs to be in its own folder, like:  
`movies\Gone Girl (2014)\Gone Girl (2014).mkv`  
See this [FAQ](./FAQ#do-i-really-need-to-reorganize-my-movies) for more details.

If you are starting a new library, start adding movies or TV shows!

### Docker on Linux on VMware on Windows. Are you *crazy*?
This project evolved from what I had originally built for myself using Docker containers running directly on a NAS. Through discussions with friends, it became apparent that this was simply not an option for everyone. Could they install directly on their Windows machines? Of course, but there are gaps in Radarr etc. (for my needs) that I previously filled by customizing Linux Docker containers with custom scripts.  To use these scripts you need Docker on Linux, period.  How do you run Linux on Windows?  VMware Player.

### The Debian ISO is outdated. How do I download a new one?
The current install uses the [Debian 10.3 CD](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-10.3.0-amd64-netinst.iso). If you want to run another version (10.4 for example), simply edit the factory ISO by copying everything under the [`ISO changes`](https://github.com/TheCaptain989/moviegnomes/tree/master/ISO%20changes) folder to the root of the ISO, directories and all.

### Do I *really* need to reorganize my movies?
\<sigh\> Does each of your music albums have it's own subdirectory?  Does each of your TV shows have it's own subdirectory?  The answer to both of these is likely yes.  So why should movies be any different?  
The idea here is *automation*.  So please, just give up whatever manually managed fold structure you have been maintaining and bite the bullet.  The [Radarr wiki](https://github.com/Radarr/Radarr/wiki/Create-a-Folder-for-Each-Movie "Create a Folder for Each Movie") details some good, automated ways to do this.

I would make one small edit to the Linux shell script from the link above to include all related files (like subtitles, etc.):  
```shell
cd /path/to/your/movies/files/
find . -name "*.mkv" -exec sh -c 'mkdir "${1%.*}" ; mv "${1%}*" "${1%.*}" ' _ {} \;
```

### I don't like the way *(blank)* is configured.
After initial install, this setup is yours. Change it, mold it, extend it.  Add new containers!

### What this is NOT!
'Movie Gnomes' does not contain any copyrighted material nor is it a media library. By itself it provides no access to any media.