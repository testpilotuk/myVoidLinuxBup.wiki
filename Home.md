# My Void Linux Base Install

## Introduction
Welcome to the my VoidLinux backup wiki! These are my personal notes to guide me through installing Void Linux Base image and create a customised version of an Openbox desktop with the X11 display server and Pipewire for sound. If others are able to make use of it that's great too, I will attempt to make this wiki more legible over time. Also note that the Void linux official documentation is improving all the time and you may be able to configure your system using only that as a guide.

During the install you will use the following credentials:

Username 'root' and the password 'voidlinux'

[[https://github.com/testpilotuk/myVoidLinuxBup/raw/main/images/testpilotuk-openbox-desktop.png]]

### Prerequisites
- A working ISO of a X86_64 VoidLinux base Live Image burned to a USB stick
- Knowledge of how to boot from a USB
- Previous experience installing linux
- Confidence in using the command line
- Time to spare and a willingness to try

<strong>NOTE: </strong>On the [download page](https://voidlinux.org/download/) you have a choice of glibc or musl. If you are unsure which one you would like to use choose glibc.

* * *
## Installing the base system
### xbps package manager
The package manager for Void is XBPS and the following commands will get you started:
`sudo xbps-install -S` (syncs mirrors)  

`sudo xbps-install -Su` (updates installed software)  

`sudo xbps-query -Rs` *item-to-search-for*  

`sudo xbps-install -S` *item-to-install*  

`sudo xbps-remove` *item-to-remove*

For a more in-depth description see: [Void Linux XBPS Package Manager](https://docs.voidlinux.org/xbps/index.html)

### Installation
Run the folowing command to start the install process:
`# void-installer`

<strong>NOTE: </strong>Install the network version - not local

### Partitioning
Use CFdisk for partioning and use DOS (MBR) for BIOS systems (gpt for efi)

<strong>NOTE: </strong>I use 3 Primary partions for my MBR install:
- boot vFAT32 = 1GB
- swap = 2x Ram
- / = rest of disk

reboot after install

### User not created after install
`# useradd -m` *username*  

`# passwd` *password* (then follow prompts)  

`# usermod -a -G wheel,floppy,audio,video,cdrom,optical,kvm,xbuilder` *username*  

`# su` *username*  

`$ mkdir Documents Downloads Music Pictures Public videos`  

### Setup mirrors including non-free repository
First setup your main repo
`$ sudo mkdir -p /etc/xbps.d`  

`$ sudo cp /usr/share/xbps.d/00-repository-main.conf /etc/xbps.d/`  

<strong>NOTE: </strong>Edit the copied config file in /etc/xbps.d/ to change the default repo to a repository near you using [Void Mirrors](https://docs.voidlinux.org/xbps/repositories/mirrors/index.html) to find the one nearest to your location, **IMPORTANT**: keep /current at the end eg `https://repo-de.voidlinux.org/current`  

`$ sudo xbps-install -S` (to sync mirrors)  

Update the xbps package manager
`$ sudo xbps-install -u xbps`  

Get the non free repo 
`$ sudo xbps-install -S void-repo-nonfree`  

Copy it over to your /etc/xbps.d/ dir and edit the file as you did above with the main repo.
`$ sudo cp /usr/share/xbps.d/10-repository-nonfree.conf /etc/xbps.d/`  

`$ sudo xbps-install -Su`  (to check for updates)

I use xorg for my display server, dbus for inter-process comms, elogind tracks logged in users and I prefer to use vim rather than vi. I also install psmisc proc filesystem utilities for killall etc.  
`$ sudo xbps-install -S xorg dbus elogind vim psmisc`

I then grab networking tools  
`$ sudo xbps-install -S NetworkManager avahi nss-mdns firefox`  

Now I install other desktop related tools. If you want wallpaper use firefox 
`$ startx /usr/local/bin/firefox`
And search using google or install gnome-backgrounds and/or mate/backgrounds

`$ sudo xbps-install xwallpaper xdg-desktop-portal-gtk nerd-fonts nerd-fonts-otf lightdm lightdm-gtk3-greeter`  

and some essentials  

`$ sudo xbps-install -S git curl wget alacritty  fontmanager cups system-config-printer Thunar leafpad`  
<strong>NOTE: </strong>Polkit will be installed with the above as a dependency

Improve firefox font rendering by taking away bitmap fonts  
`$ sudo ln -s /usr/share/fontconfig/conf.avail/70-no-bitmaps.conf /etc/fonts/conf.d/`

Create symbolic links to auto run services:  

`$ sudo ln -s /etc/sv/dbus /var/service`  

`$ sudo ln -s /etc/sv/elogind /var/service`

`$ sudo ln -s /etc/sv/avahi-daemon /var/service`  

`$ sudo ln -s /etc/sv/cupsd /var/service`  

Now start those services:  

`$ sudo sv up dbus`  

`$ sudo sv up elogind`

`$ sudo sv up avahi-daemon`  

`$ sudo sv up cupsd`  

Set keyboard layout if needed:  

`$ sudo setxkbmap -layout gb`

## Edit lightdm.conf

`$ sudo vim /etc/lightdm/lightdm.conf`  

type `/Seat` to search for that section  

uncomment greeter-session and change to your greeter eg `lightdm-gtk3-greeter`  

`:wq` to write the file and quit vim.

## Install some favourites

`$ sudo xbps-install btop exa starship tldr neofetch ImageMagick feh gimp inkscape libreoffice`  

## Sound with Pipewire
`$ sudo xbps-install -S pipewire wireplumber qpwgraph`  

For a guidence on the initial setup of Pipewire read the [Void Linux Hanbook](https://docs.voidlinux.org/config/media/pipewire.html). I originally linked to Yurifuko's github Wiki on how to configure pipewire with wireplumber but the content of that page has changed and no longer reflects its title.  

* * *


