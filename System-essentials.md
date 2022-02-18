I like to keep my system relatively minimalistic, trying to have some control over which package gets installed and why. Although some may prefer to use [Arch Linux](https://archlinux.org/) ([btw](https://www.reddit.com/r/linuxmemes/comments/9xgfxq/why_i_use_arch_btw/)) or [Gentoo](https://www.gentoo.org/) to achieve this, I have used Debian and its derivatives for many, many years now and grown quite fond of them. Thus, I usually opt for a [Debian minimal install](https://www.debian.org/CD/netinst/). Given the obvious barebones nature of a minimal install, quite a few things are required in order to get the system up and running. The following is a list of more or less essential packages installed using `build/system_setup.sh`:

* [xorg](https://www.x.org/wiki/) - Provides the fundamental visual display capabilities of the system.
* [bspwm](https://github.com/baskerville/bspwm) - Highly configurable [tiling](https://en.wikipedia.org/wiki/Tiling_window_manager) window manager. 
* [sxhkd](https://github.com/baskerville/sxhkd) - Used to configure keyboard shortcuts; is included with bspwm.
* [picom](https://github.com/yshui/picom) - Stand-alone compositor for X.org that enables transparency and shadows.
* [kitty](https://sw.kovidgoyal.net/kitty/) - Flexible, keyboard oriented, and fast terminal emulator.
* [polybar](https://github.com/polybar/polybar) - Easy to use and configurable status bar.
* [suckless-tools](https://tools.suckless.org/) - Provides [dmenu](https://tools.suckless.org/dmenu/), which is required for [passmenu](https://git.zx2c4.com/password-store/tree/contrib/dmenu/passmenu).
* [rofi](https://github.com/davatorium/rofi) - Application launcher and replacement for dmenu.
* [pass](https://www.passwordstore.org/) - Lightweight, convenient password manager. 
* [rofi-pass](https://github.com/carnager/rofi-pass) - Front-end to pass using rofi.
* [ufw](https://wiki.ubuntu.com/UncomplicatedFirewall) - Short for Uncomplicated Firewall; a front-end to [iptables](https://linux.die.net/man/8/iptables).
* [rsync](https://linux.die.net/man/1/rsync) - Fast and flexible file syncing.
* [unzip](https://linux.die.net/man/1/unzip) - You guessed it; it unzips archives.
* [curl](https://curl.se/) - Command-line tool for transferring data.
* [make](https://www.gnu.org/software/make/) - Required to build and install packages using [makefiles](https://www.gnu.org/software/make/manual/make.html#Introduction).
* [cmake](https://cmake.org/) - Cross-platform, open-source software for build automation, testing, packaging and installation of software.
* [feh](https://feh.finalrewind.org/) - Tiny program used to set the wallpaper.
* [arandr](https://christian.amsuess.com/tools/arandr/) - Front-end to [XRandR](https://www.x.org/wiki/Projects/XRandR/), used to configure monitors and screen resolution.
* [zathura](https://pwmt.org/projects/zathura/) - Minimalistic and highly configurable PDF viewer.
* [Mullvad](https://mullvad.net/sv/) - [VPN](https://en.wikipedia.org/wiki/Virtual_private_network) that tunnels traffic between my machine(s) and the internet.
* [Syncthing](https://syncthing.net/) - Secure and easy to use continuous file synchronization program.
* [neofetch](https://github.com/dylanaraps/neofetch) - Command-line tool used to display system information.
* [software-properties-common](https://packages.debian.org/sid/admin/software-properties-common) - Provides some useful tools for adding and removing [PPAs](https://launchpad.net/ubuntu/+ppas).
* [apt-transport-https](https://manpages.ubuntu.com/manpages/bionic/man1/apt-transport-https.1.html) - Allows the use of repositories accessed via [HTTPS](https://en.wikipedia.org/wiki/HTTPS).
* [build-essential](https://packages.debian.org/en/sid/build-essential) - Includes packages necessary for compiling software.

* [xinput]() - TODO.
* [ranger]() - TODO.
* [fzf]() - TODO.
* [scrot]() - TODO.
* [python3-pip]() - TODO.
* [network-manager]() - TODO.