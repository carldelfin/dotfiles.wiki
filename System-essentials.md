I like to keep my system to a bare minimum, or at least having some degree of control over which package gets installed and why. Although some may prefer to use [Arch Linux](https://archlinux.org/) (btw) to achieve this, I have used Debian and its derivatives for many, many years now and grown quite fond of them. Thus, I usually opt for a [Debian minimal install](https://www.debian.org/CD/netinst/). Given the obvious barebones nature of a minimal install, quite a few things are required in order to get the system up and running. The following is a list of (relatively) essential packages, in the order they are installed using `build/system_setup.sh`:

* [xorg](https://www.x.org/wiki/) - Provides the fundamental visual display capabilities of the system.
* [bspwm](https://github.com/baskerville/bspwm) - Highly configurable [tiling](https://en.wikipedia.org/wiki/Tiling_window_manager) window manager.
* [picom](https://github.com/yshui/picom) - Stand-alone compositor for X.org that enables transparency and shadows.
* [kitty](https://sw.kovidgoyal.net/kitty/) - Flexible, keyboard oriented, and fast terminal emulator.
* [polybar](https://github.com/polybar/polybar) - Easy to use and configurable status bar.
* [suckless-tools](https://tools.suckless.org/) - Provides [dmenu](https://tools.suckless.org/dmenu/), which is required for [passmenu](https://git.zx2c4.com/password-store/tree/contrib/dmenu/passmenu).
* [rofi](https://github.com/davatorium/rofi) - Application launcher and replacement for dmenu.
* [pass](https://www.passwordstore.org/) - Lightweight, fast and super easy password managment. 
* [rofi-pass](https://github.com/carnager/rofi-pass) - Front-end to pass using rofi.
* [ufw](https://wiki.ubuntu.com/UncomplicatedFirewall) - Easy to use front-end to [iptables](https://linux.die.net/man/8/iptables).
* [rsync](https://linux.die.net/man/1/rsync) - Fast and flexible file synchronizer.
* [unzip](https://linux.die.net/man/1/unzip) - You guessed it; it unzips archives.
* [curl](https://curl.se/) - Command-line tool for transferring data.
* [make](https://www.gnu.org/software/make/) - Required to build and install packages using [makefiles](https://www.gnu.org/software/make/manual/make.html#Introduction).
* [gcc](https://gcc.gnu.org/) - Provides front-ends and compilers for several languages, including C, C++ and Fortran.
* [hsetroot](https://github.com/himdel/hsetroot) - Required to set a plain color for desktop background.
* [arandr](https://christian.amsuess.com/tools/arandr/) - Front-end to [XRandR](https://www.x.org/wiki/Projects/XRandR/), used to configure monitors and screen resolution.
* [ranger](https://github.com/ranger/ranger) - Minimalistic command-line file manager.
* [nautilus](https://wiki.gnome.org/Apps/Files) - Non-minimalistic GUI file manager.
* [lightdm](https://github.com/canonical/lightdm) - Lightweight display manager.
* [jq](https://stedolan.github.io/jq/) - Lightweight command-line [JSON](https://en.wikipedia.org/wiki/JSON) processor, used by `scripts/sync.sh`.
* [Mullvad](https://mullvad.net/sv/) - [VPN](https://en.wikipedia.org/wiki/Virtual_private_network) that tunnels traffic between my machine and the internet.
* [Syncthing](https://syncthing.net/) - Secure and easy to use continuous file synchronization program.
* [apt-listbugs](https://manpages.debian.org/testing/apt-listbugs/apt-listbugs.1.en.html) - Retrieves bug reports from the Debian Bug Tracking System in order to check whether an installation/upgrade is safe. 