# Install dwm after a Base Void Linux install
This consists of my notes take from watching the video tutorials given by **Jake@Linux** on youTube.
Watch the videos for a full appreciation of the process.

Use my Openbox tutorial to install Void up to and Including the dbus and elogind installs and service
setup.

```
$ sudo xbps-install -S xorg xinit git make vim psmisc
$ sudo xbps-install -S base-devel libX11-devel libXft-devel libXinerama-devel freetype-devel fontconfig-devel
$ sudo xbps-install -S firefox
```

`$startx /usr/local/bin/firefox`
Navigate to suckless.org and download dwm and st (tarballs).

`mkdir .config` plus any user dirs you would like
`mkdir .config/suckless` and cd into it
move the dwm and st tarballs to the suckless dir.
run `tar -xvf` on both the dwm and st tarballs to extract them.

cd into *dwm* and *st* in turn and run: `$ sudo make clean install` in each dir.

`$ startx /usr/local/bin/dwm` 

**Tip**: open a terminal with alt + shift + Return
**Tip**: close a window with alt + shift + c
Note that by default the alt key is the default meta key.

The above install method:
download a tarball from suckless to your .config/suckless dir then extract using `tar -xvf`, cd
into the new dir and run `sudo make clean install` will be the same for all suckless tools so
further instructions will just state *download and install x*.

Now, in the terminal:
`$ vim .xinitrc` and enter the following:

*exec /usr/local/bin/dwm*

On reboot you only need to enter `$ startx` to start dwm.

## Patching

### Example: Adding a systray

- In a terminal `$ firefox` - Firefox opens on workspace 9 by default.
- Navigate to suckless.org 
- click dwm > patches and scroll down to the systray patch
- download by right-clicking and clicking 'save link as' 
- save the .diff link in .config/suckless/dwm folder.
- then go to the tools menu and click on slstatus and git clone the given link
- cd into slstatus

`$ sudo make clean install`

`vim .xinitrc` and before the exec line enter:
*slstatus &*

cd into the dwm dir and ls  - its handy to see the name of the file you will be patching
`$ patch -p1 < dwm-systray-6.4.diff`

If the patch passes without any errors then:
`$ sudo cp config.def.h config.h`

`$ sudo make clean install`

If there are errors follow this method:
- The output text will tell you which lines failed and give you the filename you need to correct.
- If you run ls you should see the file(s) in question and also a rejected file with a .rej extension
- eg. if the issue is with config.def.h there should also be a config.def.h.rej file. To edit with vim
 `vim config.def.h`  then run the following command to get a vertical split view of both files:
 `:new config.def.h.rej` to move between splits *ctl + w + w*
-  In the reject file, look for lines that need to be added which will start with a plus sign 
or lines that need to be deleted which will start with a minus sign. 
-  Insert or delete them in the appropriate place in the file by using unchanged lines in both files as a guide.

`$ sudo cp config.def.h config.h`

`$ sudo make clean install`

logout/login then `startx`

This process is the same for all patches so for further patches I will only state *patch x*.



In order to test the new systray `$ sudo xbps-install -S flameshot` as flameshot will use the systray. Run flameshot from the terminal to test it.

## Install the autostart patch
Download the autostart patch from suckless.org and patch. 

Now `$ mkdir .dwm` in your home dir and cd into it
`$ vim autostart.sh` and enter the following lines:

```bash
#! /bin/bash
#
slstatus &
```

save and quit

Make autostart.sh executable `$ chmod +x autostart.sh`  and delete slstatus line in .xinitrc as it's no longer needed.
 
## Install wallpaper

`$ sudo xbps-install -S xwallpaper`
Either download some wallpaper using Firefox or use xbps-install to install wallpapers/backgrounds such as Gnome's backgrounds (see my openbox installation notes).

`$ cd .dwm` 
`$ vim autostart.sh`
add a new line:
*xwallpaper --zoom ~/path-to-wallpaper/filename &*

## Install Patch 3 - vanity gaps

Get the dwm Vanity Gaps patch from [Bakkeby's github repos](https://github.com/bakkeby).
click on patches repo and scroll to the latest vanitygaps patch, click it and then click `raw` (top right in the file's title bar). Select all and copy the raw text. 

In a terminal, cd to the dwm dir and 
`$ vim dwm-vanity.diff` then paste the copied text.

Install the patch in the same manner explained above.

## Install demenu

- Dowload from the suckless/tools section and install.
- logout/login `startx` and use *mod + p* to run dmenu

## Change startup

`$ vim .bash_profile`
on a new line type:

`[[ $(ps -e | grep startx) = '']] && startx`

Quit dwm and exit tty login session then login and you should just start an x session on login.

## More patches
download and install the exitmenu and restartsig patches.

**Tip**: for the dmenu exit menu use alt + shift + e

## Editing config files
Edit config.def.h or confing.h directly then `make clean install`.

