# Install and patch dwm
These are my own notes taken from various sources and, although you are welcome to use them, it would be best to also do your own research. In particular, I would read the suckless.org documentation.

Use my Base install notes to install the Void Base and useful packages before adding the dwm desktop and then add these dependencies for dmw.

```
$ sudo xbps-install -S xinit make base-devel libX11-devel libXft-devel libXinerama-devel freetype-devel fontconfig-devel
```

`mkdir .config` plus any user dirs you would like
`mkdir .config/suckless` and cd into it
Download dwm, st and dmenu using:

```
$ git clone git://git.suckless.org/dwm
$ git clone git://git.suckless.org/st
$ git clone git://git.suckless.org/dmenu
```

$ cd into each of the above new dirs, create a new branch, install and commit the changes:

```
$ git branch new-branch-name (eg my_dwm)
$ git checkout new-branch-name
$ make
$ sudo make install
$ git add .
$ git commit -m "Make initial install"
```
Install dwm and other suckless tools in this manner.

To start your desktop 
`$ startx /usr/local/bin/dwm` 

**Tip**: open a terminal with alt + shift + Return
**Tip**: close a window with alt + shift + c
**Tip**: logout out of dwm desktop with alt + shift + q
Note that by default the alt key is the default meta key.

## Lightdm

Create a .desktop entry for dwm:

$ sudo mkdir /usr/share/xsessions
$ sudo vim /usr/share/xsessions/dwm.desktop

Make the following entry:

[Desktop Entry]
Encoding=UTF-8
Name=Dwm
Comment=Dynamic window manager
Exec=dwm
Icon=dwm
Type=XSession

`$ sudo ln -s /etc/sv/lightdm /var/service`  

`$ sudo loginctl reboot`  

## Single Window Manager
If you intend to install dwm as your only Window Manager then there is no need to install Lightdm. Just edit ~/.xsession in your faveourite text editor and enter the line:<br />
exec		dwm

You would then just enter `startx` after login and dwm will start.

If you would like to enter dwm on login without typing `startx` edit your .bash_profile and enter:<br />
`[[ $(ps -e | grep startx) = ' ' ]] && startx`

## Patching

### Example: Adding a systray

- In a terminal `$ firefox` - Firefox opens on workspace 9 by default.
- Navigate to suckless.org 
- click dwm and then patches and scroll down to the systray patch
- download by right-clicking and clicking 'save link as' 
- save the .diff link in .config/suckless/dwm folder.
- then go to the tools menu and click on slstatus and git clone the given link
- cd into slstatus and install in the method used for other suckless tools (dwm, st etc...)

`vim ~/.xinitrc` and enter:
*slstatus &*

cd into the dwm dir and ls  - its handy to see the name of the file you will be patching
`$ patch -p1 < dwm-systray-6.4.diff`

If the patch passes without any errors then:
```
$ sudo cp config.def.h config.h
$ make
$ sudo make install
```

If there are errors follow this method:
- The output text will tell you which lines failed and give you the filename you need to correct.
- If you run ls you should see the file(s) in question and also a rejected file with a .rej extension
- eg. if the issue is with config.def.h there should also be a config.def.h.rej file. To edit with vim
 `vim config.def.h`  then run the following command to get a vertical split view of both files:
 `:new config.def.h.rej` to move between splits use the key combo *ctl + w + w*
-  In the reject file, look for lines that need to be added which will start with a plus sign 
or lines that need to be deleted which will start with a minus sign. 
-  Insert or delete them in the appropriate place in the target file by using unchanged lines in both files as a guide.

```
$ sudo cp config.def.h config.h
$ make
$ sudo make install

```

logout/login

This process is the same for all patches so for further patches I will only state *patch x*.



In order to test the new systray `$ sudo xbps-install -S flameshot` as flameshot will use the systray. Run flameshot from the terminal to test it.

## Install the autostart patch
Download the autostart patch from suckless.org and patch. 

Now `$ mkdir .dwm` in your home dir and cd into it
`$ vim autostart.sh` and enter the following lines:

```
#! /bin/bash
#
slstatus &
```

save and quit

Make autostart.sh executable `$ chmod +x autostart.sh`  and delete the slstatus line in .xinitrc as it's no longer needed.
 
## Install wallpaper

`$ sudo xbps-install -S xwallpaper`
Either download some wallpaper using Firefox or use xbps-install to install wallpapers/backgrounds such as Gnome's backgrounds (see my openbox installation notes).

`$ cd .dwm` 
`$ vim autostart.sh`
add a new line:
*xwallpaper --zoom ~/path-to-wallpaper/filename &*

## Install vanity gaps

Get the dwm Vanity Gaps patch from [Bakkeby's github repos](https://github.com/bakkeby).
click on patches repo and scroll to the latest vanitygaps patch, click it and then click `raw` (top right in the file's title bar). Select all and copy the raw text. 

In a terminal, cd to the dwm dir and 
`$ vim dwm-vanity.diff` then paste the copied text.

Install the patch in the same manner explained above.

## More patches
I like to install the following additional patches on dwm:

hide-vacant-tags<br />
pertag<br />
center<br />
attatch-bottom<br />
actualfullscreen<br />
bar-height-spacing<br />
cyclelayouts<br />
named scratchpads (but not dwm-scratchtagwins)<br />
restartsig</br />
exitmenu</br />

nice to have but more and more I prefer to keep it simple:<br />
alternativetags<br />
colorbar<br />

**NOTE**: I use clearine as a logout UI not a patch.

and I install the following patches on st:<br />
alpha<br />
scrollback<br />
scrollback-reflow<br />
scrollback-mouse<br />
scrollback-mouse-altscreen

## Editing config files
Edit config.def.h and then copy to config.h

```
$ make
$ sudo make install
```
## Sources
[The Suckless.org documentation](https://suckless.org/)

[Juan Castro's Blog post](https://blog.juancastro.xyz/en/posts/dwm/)

[Codeberg article on installing the Jonaburg Picom Fork](https://codeberg.org/cyberneko/picom-jonaburg-template)

[Jonaburg's Picom Github page](https://github.com/jonaburg/picom)

[Bakkeby's Patches repo (I don't use flexipatch)](https://github.com/bakkeby/patches)

[Jake@Linux's YouTube Page](https://www.youtube.com/@JakeLinux)

[Ben Mills's dwm.desktop entry](https://github.com/benmills/dwm/blob/master/pkg/dwm/usr/share/xsessions/dwm.desktop)