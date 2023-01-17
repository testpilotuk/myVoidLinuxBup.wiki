# Void Linux X86_64 Base Image Install Guide (for me)
<p>Welcome to the my VoidLinux backup wiki! These are my personal notes to guide me through installing Void Linux Base image and create a customised version of an Openbox desktop with X11 display server and Pipewire for sound. If others are able to make use of it that's great too, I will attempt to make this wiki more legible over time. During the install you will use the following credentials</p>
<p>User 'root' and the password 'voidlinux'<p>

[[https://github.com/testpilotuk/myVoidLinuxBup/blob/main/images/testpilotuk-openbox-desktop.png|alt=Openbox desktop]]

<hr>

## xbps package manager
<pre>
<code>sudo xbps-install -S   (syncs mirrors)</code>
<code>sudo xbps-install -Su  (updates installed software)</code>
<code>sudo xbps-query -Rs    (item to search for)</code>
<code>sudo xbps-install -S   (item to install)</code>
<code>sudo xbps-remove       (item-to-remove)</code>
</pre>

<p>For a more in-depth description see: <a href="https://docs.voidlinux.org/xbps/index.html">Void Linux XBPS Package Manager</a></p>
<p>Run the folowing command to start the install process:<br>
<code>$ void-installer</code></p>
<p><strong>NOTE: </strong>Install the network version - not local</p>

## Partitioning
<p>
use CFdisk for partioning.<br>
use DOS (MBR) for BIOS system (gpt for efi)</p>
<p><strong>NOTE: </strong>I use 3 Primary partions:</p>
<ol>
<li>boot vFAT32 = 1GB</li>
<li>swap = 2x Ram</li>
<li>/ = rest of disk</li>
</ol>
<p>reboot after install</p>

## User (my user was not created after install)
<p>
<code># useradd -m chris </code><br>
<code># passwd chris (then follow prompts)</code><br>
<code># usermod -a -G wheel,floppy,audio,video,cdrom,optical,kvm,xbuilder chris</code><br>
<code># mkdir Documents Downloads Music Pictures Public videos</code></p>

## Setup mirrors including non-free repository
<pre>
<code>$ sudo xbps-install -Su xbps</code>
<code>$ sudo xbps-install -S void-repo-nonfree</code>
<code>$ sudo mkdir -p /etc/xbps.d</code>
<code>$ sudo cp /usr/share/xbps.d/00-repository-main.conf /etc/xbps.d/</code> 
<code>$ sudo cp /usr/share/xbps.d/10-repository-nonfree.conf /etc/xbps.d/</code>
</pre>
<p><strong>NOTE: </strong>Edit the config files to a repository near you using <a href="https://docs.voidlinux.org/xbps/repositories/mirrors/index.html">Void Mirrors</a> as a guide.<br>
keep /current at the end eg https://repo-de.voidlinux.org/current</p>
<p>
<code>$ sudo xbps-install -S (to sync mirrors)</code><br>
<code>$ sudo xbps-install -Su  (check for updates)</code><br>
<code>$ sudo xbps-install -S xorg dbus elogind vim psmisc</code>
</p>
<p> I use xorg for my display server, dbus for inter-process comms, elogind tracks logged in users and I prefer to use vim rather than vi. I also install psmisc proc filesystem utilities for killall etc.</p>

<p>Symbolic links to auto run services:<br>
<code>$ sudo ln -s /etc/sv/dbus /var/service</code><br>
<code>$ sudo ln -s /etc/sv/elogind /var/service</code></p>
<p>
Start services now:<br>
<code>$ sudo sv up dbus</code><br>
<code>$ sudo sv up elogind</code></p>
<p>
Set keyboard layout if needed:<br>
<code>$ sudo setxkbmap -layout gb</code></p>

<hr>

## Window manager
<pre>
<code>$ sudo xbps-install openbox obconf obmenu-generator picom tint2 xterm</code>
<code>$ sudo xbps-install lightdm lightdm-gtk3-greeter alacritty lxappearance</code> 
<code>$ sudo xbps-install nitrogen pipewire wireplumber qpwgraph NetworkManager git curl wget</code>
<code>$ sudo xbps-install fontmanager firefox dmenu xdg-desktop-portal-gtk cups avahi nss-mdns</code>
<code>$ sudo xbps-install gnome-backgrounds mate-backgrounds nerd-fonts nerd-fonts-otf</code>
<code>$ sudo xbps-install system-config-printer Thunar leafpad</code>
</pre>
<p><strong>NOTE: </strong>Polkit will be installed as a dependency</p>
<p>
<code>$ sudo ln -s /etc/sv/cupsd /var/service</code><br>
<code>$ sudo ln -s /etc/sv/avahi-daemon /var/service</code><br>
<code>$ sudo sv up cupsd</code><br>
<code>$ sudo sv up avahi-daemon</code><br>
<code>$ system-config-printer</code></p>
<p><strong>NOTE: </strong>If you are installing on a VM you may need to edit picom.conf and comment out the vsync entry. I usually like to create my own configs as I learn over time but in this case my picom.conf is copied directly from Derek Taylor's (<a href="https://distro.tube/">DistroTube</a>) gitlab dotfiles repo as I am still studying picom and it's options. For now I will be staying with DT's config as it is a very readable, short-and-to-the-point config file and is well commented.</p>

<hr>

### Edit lightdm.conf

<code>$ sudo vim /etc/lightdm/lightdm.conf</code><br>
<code>/Seat</code></p>
<p>uncomment greeter-session  and change to your greeter eg lightdm-gtk3-greeter</p>
<p><code>:wq</code></p>
<hr>
<p><code>$ sudo ln -s /etc/sv/lightdm /var/service</code></p>
<p>Now login using your new graphical login manager</p>

### Now install some favourites

<p><code>$ sudo xbps-install btop exa starship tldr neofetch ImageMagick feh</code><br>
<code>$ sudo xbps-install gimp inkscape libreoffice</code></p>
<p><strong>NOTE: </strong>My rc.xml config assigns ImageMagick to the print screen key for screen shots.</p>

<hr>

### Create and edit autostart

<p>
<code>$ vim .config/openbox/autostart</code></p>
<pre>
Enter the following lines:
    xrandr --output Virtual-1 --mode 1920x1080 --rate 60
    tint2 &
    nitrogen --restore 
</pre>
<p>or you could just git clone my dotfiles<br>
<code>$ git clone https://github.com/testpilotuk/myVoidLinuxBup.git</code></p>
<p>Now create directories on your system and copy the config files</p>

<p>Set a new background using nitrogen by clicking preferences and adding the directories  for the backgrounds you installed.<br>
Now logout and log back in to check everything is working as expected.</p>
<hr>

## Pipewire set up

<p>For a complete tutorial on the initial setup of Pipewire read <a href="https://github.com/yurifuko/dotfiles/wiki/Guides#how-to-pipewire-w-wireplumber-on-void-linux">Yurifuko's Wiki</a></p>

<p>Edit .config/openbox/autostart and add pipewire & to the file like this:<br>
<pre>
xrandr --output Virtual-1 --mode 1920x1080 --rate 60 &
picom --config ~/.config/picom/picom.conf &
pipewire &
(sleep 2s && nitrogen --restore --set-scaled) &
tint2 & </pre>

<code>$ loginctl reboot</code></p>

<hr>

### Some customisation 

<p>
<code>$ sudo xbps-install breeze gnome-themes-standard</code><br>
<code>$ sudo xbps-remove lxappearance-obconf</code> - cures segmentation error if you have it<br>
<code>$ obmenu-generator -p</code> - generates a menu based on installed apps</p>      

<p>Edit the .config/obmenu-generator/config.pl and change geany to leafpad</p>
<p>Go to your right click menu > advanced settings > obmenu-generator > Menu Schema and change the menu default apps to ones you have installed</p>

<p>For some nice <a href="https://github.com/addy-dclxvi/openbox-theme-collections">openbox themes</a>: <br>
<code>$ git clone https://github.com/addy-dclxvi/openbox-theme-collections ~/.themes</code></p>

<p>For some nice <a href="https://github.com/downthecrop/tint2-theme-collections">tint2 themes</a>: <br>
<code>$ git clone https://github.com/downthecrop/tint2-theme-collections.git ~/.config/tint2</code></p>

<p>
<code>$ obconf</code> - openbox theme changer I chose Raven<br>
<code>$ lxappearance</code> - gtk theme changer I chose Adwaita-dark</p>

<p>
Improve firefox font rendering by taking away bitmap fonts<br>
<code>$ sudo ln -s /usr/share/fontconfig/conf.avail/70-no-bitmaps.conf /etc/fonts/conf.d/</code></p>

<hr>

### Logout UI

<p>For this I use Clearine see okitavera's <a href="https://github.com/okitavera/clearine">github page</a><br>
<code>$ sudo xbps-install -S clearine</code></p>
<p>Copy /etc/clearine.conf to ~/.config/clearine.conf and change the commands as we are using elogind:<br>
<code>restart = loginctl reboot</code><br>
<code>shutdown = loginctl poweroff</code></p>
<p>Or just copy my config over to ~/.config/</p>
<p>Also, it would be a good idea to read the <a href="https://docs.voidlinux.org/config/power-management.html">Void Linux Power Management page.</a></p>

<hr>

## Notes:

<p>
YouTube <a href="https://youtu.be/N_8ieQAThqk">video by General F Stab</a> on installing Void Linux with i3-gaps</p>

<p>
YouTube <a href="https://youtu.be/r5HzpWK7SBY">video by downthecrop</a> on installing Openbox</p>

<p>
YouTube <a href="https://youtu.be/T-rQ7iV0agY">video by DistroTube</a> on installing Openbox</p>

<pre>
Edit:
.config/tint2rc (for panel changes)
.config/openbox/rc.xml (for keybindings)

or use your new right click menu links
</pre>
