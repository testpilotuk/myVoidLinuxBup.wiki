# Install the Openbox window manager

First I install the basic packages I need for Openbox and that includes xterm as you will be able to access that terminal from the right-click menu when you first log in to Openbox. Once the menu has been configured you can access the other programs installed on your system. Obmenu-generator will help us with that, picom is a compositor, tint2 handles our panel / taskbar and lightdm is our display manager.

`$ sudo xbps-install -S openbox obconf obmenu-generator picom tint2 xterm lxappearance `  

<strong>NOTE: </strong>If you are installing on a VM you may need to edit picom.conf and comment out the vsync entry.  

### Create and edit autostart  

`$ vim .config/openbox/autostart`  

Enter the following lines:  
```
picom --config ~/path-to-picom.conf &
pipewire &
(sleep 2s && xwallpaper --zoom ~/path-to-wallpaper/filename) &
wireplumber &
tint2 &

``` 
or you could just git clone my dotfiles  
`$ git clone https://github.com/testpilotuk/myVoidLinuxBup.git`  
<strong>NOTE: </strong>My rc.xml config assigns ImageMagick to the print screen key for screen shots.  

If you have n't started lightdm yet now's the time
`$ sudo ln -s /etc/sv/lightdm /var/service`  

`$ loginctl reboot`  

Now login using your new graphical login manager (may need a reboot).

* * *

## Some customisation 
`$ sudo xbps-install breeze gnome-themes-standard`  

`$ obmenu-generator -p`  to generate a menu based on installed apps  

Edit the .config/obmenu-generator/config.pl and change geany to leafpad (unless you decided to install geany).
Go to your right click menu and choose `advanced settings > obmenu-generator > Menu Schema` and change the menu's default apps to ones you have installed

`$ obconf` - openbox theme changer  

`$ lxappearance` - gtk theme changer

Edit:
.config/tint2rc (for panel changes) and .config/openbox/rc.xml (for keybindings) or use your new right click menu links and edit in your favourite GUI text editor.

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

## Useful links:
YouTube [video by General F Stab](https://youtu.be/N_8ieQAThqk) on installing Void Linux with i3-gaps

YouTube [video by downthecrop](https://youtu.be/r5HzpWK7SBY) on installing Openbox

YouTube [video by DistroTube](https://youtu.be/T-rQ7iV0agY) on installing Openbox

