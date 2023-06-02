# Void Linux X86_64 Base Image Install Guide (for me)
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

The first step is to setup your main repo by creating a new directory in /etc, copying over the config files and editing them:

```
$ sudo mkdir -p /etc/xbps.d
$ sudo cp /usr/share/xbps.d/00-repository-main.conf /etc/xbps.d/

```

<strong>NOTE: </strong>Edit the copied config file in /etc/xbps.d/ to change the default repo to a repository near you using [Void Mirrors](https://docs.voidlinux.org/xbps/repositories/mirrors/index.html) to find the one nearest to your location.<br/>
**IMPORTANT**: keep /current at the end eg `https://repo-de.voidlinux.org/current`  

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

Create symbolic links to auto run services:  

`$ sudo ln -s /etc/sv/dbus /var/service`  

`$ sudo ln -s /etc/sv/elogind /var/service`

Now start those services:  

`$ sudo sv up dbus`  

`$ sudo sv up elogind`

Set keyboard layout if needed:  

`$ sudo setxkbmap -layout gb`

* * *

## Window manager
First I install the basic packages I need for Openbox and that includes xterm as you will be able to access that terminal from the right-click menu when you first log in to Openbox. Once the menu has been configured you can access the other programs installed on your system. Obmenu-generator will help us with that, picom is a compositor, tint2 handles our panel / taskbar and lightdm is our display manager.

`$ sudo xbps-install -S openbox obconf obmenu-generator picom tint2 xterm lightdm lightdm-gtk3-greeter`  

Now I install other desktop related tools  

`$ sudo xbps-install nitrogen xdg-desktop-portal-gtk lxappearance gnome-backgrounds mate-backgrounds nerd-fonts nerd-fonts-otf`  

I then grab networking tools  

`$ sudo xbps-install -S NetworkManager avahi nss-mdns`  

and some essentials  

`$ sudo xbps-install -S git curl wget alacritty  fontmanager firefox dmenu cups system-config-printer Thunar leafpad`  

<strong>NOTE: </strong>Polkit will be installed with the above as a dependency

Let's start some more services:  

`$ sudo ln -s /etc/sv/cupsd /var/service`  

`$ sudo ln -s /etc/sv/avahi-daemon /var/service`  

`$ sudo sv up cupsd`  

`$ sudo sv up avahi-daemon`  

<strong>NOTE: </strong>If you are installing on a VM you may need to edit picom.conf and comment out the vsync entry.  

I usually like to create my own configs as I learn over time but in this case my picom.conf is copied directly from Derek Taylor's (DistroTube) [gitlab dotfiles repo ](https://distro.tube/) as I am still studying picom and it's options. For now I will be staying with DT's config as it is a very readable, short-and-to-the-point config file and is well commented.

* * *

### Edit lightdm.conf

`$ sudo vim /etc/lightdm/lightdm.conf`  

type `/Seat` to search for that section  

uncomment greeter-session and change to your greeter eg lightdm-gtk3-greeter  

`:wq` to write the file and quit vim.

`$ sudo ln -s /etc/sv/lightdm /var/service`  

Now login using your new graphical login manager

* * *

### Now install some favourites  

`$ sudo xbps-install btop exa starship tldr neofetch ImageMagick feh gimp inkscape libreoffice`  

<strong>NOTE: </strong>My rc.xml config assigns ImageMagick to the print screen key for screen shots.  

* * *

### Create and edit autostart  

$ vim .config/openbox/autostart  

Enter the following lines (change xrandr to reflect your display):  

```
xrandr --output Virtual-1 --mode 1920x1080 --rate 60
tint2 &
nitrogen --restore
``` 
or you could just git clone my dotfiles  

`$ git clone https://github.com/testpilotuk/myVoidLinuxBup.git`  

Set a new background using nitrogen by clicking preferences and adding the directories  for the backgrounds you installed.  

Now logout and log back in to check everything is working as expected.

* * *

## Sound with Pipewire
`$ sudo xbps-install -S pipewire wireplumber qpwgraph`  

For a guidence on the initial setup of Pipewire read the [Void Linux Hanbook](https://docs.voidlinux.org/config/media/pipewire.html). I originally linked to Yurifuko's github Wiki on how to configure pipewire with wireplumber but the content of that page has changed and no longer reflects its title.  

Once Pipewire is configured, edit .config/openbox/autostart and add pipewire & to the file like this:  

```
xrandr --output Virtual-1 --mode 1920x1080 --rate 60 &
picom --config ~/.config/picom/picom.conf &
pipewire &
(sleep 2s && nitrogen --restore --set-scaled) &
tint2 &
``` 

`$ loginctl reboot`  

* * *

## Some customisation 
`$ sudo xbps-install breeze gnome-themes-standard`  

`$ obmenu-generator -p`  to generate a menu based on installed apps  

Edit the .config/obmenu-generator/config.pl and change geany to leafpad (unless you decided to install geany).
Go to your right click menu and choose `advanced settings > obmenu-generator > Menu Schema` and change the menu default apps to ones you have installed

For some nice [openbox themes](https://github.com/addy-dclxvi/openbox-theme-collections) :  

`$ git clone https://github.com/addy-dclxvi/openbox-theme-collections ~/.themes`

For some nice [tint2 themes](https://github.com/downthecrop/tint2-theme-collections) :  

`$ git clone https://github.com/downthecrop/tint2-theme-collections.git ~/.config/tint2`

`$ obconf` - openbox theme changer I chose Raven  

`$ lxappearance` - gtk theme changer I chose Adwaita-dark

Improve firefox font rendering by taking away bitmap fonts  

`$ sudo ln -s /usr/share/fontconfig/conf.avail/70-no-bitmaps.conf /etc/fonts/conf.d/`

* * *

## Creating a Logout UI

For this I use Clearine - see okitavera's [github page](https://github.com/okitavera/clearine)  

`$ sudo xbps-install -S clearine`

Copy /etc/clearine.conf to ~/.config/clearine.conf and change the commands as we are using elogind:  

`restart = loginctl reboot`  

`shutdown = loginctl poweroff`

Or just copy my config over to ~/.config/  

Also, it would be a good idea to read the [Void Linux Power Management page.](https://docs.voidlinux.org/config/power-management.html)

* * *

## Notes:
YouTube [video by General F Stab](https://youtu.be/N_8ieQAThqk) on installing Void Linux with i3-gaps

YouTube [video by downthecrop](https://youtu.be/r5HzpWK7SBY) on installing Openbox

YouTube [video by DistroTube](https://youtu.be/T-rQ7iV0agY) on installing Openbox

Edit:
.config/tint2rc (for panel changes) and .config/openbox/rc.xml (for keybindings) or use your new right click menu links and edit in your favourite GUI text editor.

