[What is this?](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki)

### Ubuntu / Debian / Linux Mint / Raspbian / openSUSE

Open a terminal and run

`wget http://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

Mind the `&&` in there. When finished run `exec $SHELL` and you're done.

### Fedora

Open a terminal and run

`curl -sLO http://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

Mind the `&&` and the `sLO` switches (that's a capital `O`, not a zero).
When finished run `exec $SHELL` and you're done.

### Windows 10

* Activate 'Windows Subsystem for Linux' (WSL) in Control Panel > Programs > Turn Windows Features On or Off
* Install Ubuntu app from Microsoft Store and launch it. First time around you will be asked to enter a username and password
* Run `wget http://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup` (Mind the `&&` in there. When finished run `exec $SHELL` and you're done)

For some reason audio analysis hangs indefinitely on my win system. So for the time being I'm using `dcp_inspect`'s option `--no-audio-analysis` (`--na`)

### Notes

* [How to keep up-to-date](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools#wiki-dct-update)
* First steps: See [How to use Digital Cinema Tools](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools)

* So far this setup has been tested successfully on
    * Ubuntu 12.10, 12.04 and 11.10 (all Desktop variants)
    * Debian 6.0.4 (Squeezy)
    * Fedora 18, 16 (See a note on Fedora 18 below)
    * openSUSE 12.1
    * Linux Mint 15
    * Raspbian (Debian 7.0)

* On the first run you will be asked for your password. This is required to install some basic packages from distribution sources.

* When finished type `exec $SHELL` (mind the `$` in `$SHELL`) in the terminal and hit enter (setup will tell you to do that if required).

* Setup will install a couple of system-wide packages and will require root privileges to do that (it drops those privileges immediately after). Everything else will be installed into `~/.digital_cinema_tools`, neat and tidy. Don't mess around in there or you're on your own.

* Setup will take ~ 10 minutes on a 2-core machine, assuming a contemporary network connection (the longest step will be the ruby build, just hang on while it churns along). You don't have to stay around for that time. If required setup will ask early for your password, do its thing and finish off with a message telling you to run `exec $SHELL` (if required).

* On a Raspberry Pi, on the other hand, setup will take ~ 3 hours :)

<a name="install-a-linux-system">
* If you don't have a linux system: Install one, it's easy. You can do this in a [Virtualbox](https://www.virtualbox.org/) (available for all 3 major platforms) or as a parallel boot option, next to your Other OS's (recommended):

    * Ubuntu 12.04 Desktop ([32 bit](http://www.ubuntu.com/start-download?distro=desktop&bits=32&release=latest)) ([64 bit](http://www.ubuntu.com/start-download?distro=desktop&bits=64&release=latest)) ([Other Ubuntu Downloads](http://www.ubuntu.com/download/ubuntu/download))
    * Debian 6.0.4 Squeezy ([32 bit](http://cdimage.debian.org/debian-cd/6.0.4/i386/iso-cd/debian-6.0.4-i386-netinst.iso)) ([64 bit](http://cdimage.debian.org/debian-cd/6.0.4/amd64/iso-cd/debian-6.0.4-amd64-netinst.iso)) ([Other Debian Downloads](http://www.debian.org/releases/stable/debian-installer/))
    * Fedora 18 ([64 bit](http://download.fedoraproject.org/pub/fedora/linux/releases/18/Live/x86_64/Fedora-18-x86_64-Live-Desktop.iso)) ([Other Fedora Downloads](http://http://fedoraproject.org/en/get-fedora-options)). Short note on Fedora 18: When testing in a virtualbox there was a package conflict which didn't get resolved automatically. Had to run ```yum remove audit``` as root before running the setup script. Might be a temporary yum sloppiness, might go away or not. [Let me know](https://github.com/wolfgangw) if you run into issues with this.
    * openSUSE 12.1 ([Downloads](http://software.opensuse.org/121/en))
    * Linux Mint 15 ([Downloads](http://www.linuxmint.com/download.php))

* Setup needs to get a lot of stuff over the network, from a number of hosts, which can be [down](http://xkcd.com/908/) at any given moment. Apart from installing a bunch of distribution packages it will try and build some digital cinema-specific libraries and that can [fail](http://xkcd.com/376/), too. See the next bullet for what to do in that case.

* Setup will tell you about any errors and you can safely re-run it when, for example, your network is back up. Type `digital` and hit your `TAB` key (this will complete to `digital-cinema-tools-setup`) to run the setup script again.

* On a bad day `digital-cinema-tools-setup` will of course eat your cat. Meaning given the heterogeneous nature of OS environments things can and will fail, usually in the least convenient moment. It's safe to assume though that the worst thing likely to happen is that parts of the digital cinema tools installation will simply not work. A growing number of people tell me it's working just fine. _Your mileage may vary_.

* Every now and then run `digital-cinema-tools-setup` to keep the installed tools up-to-date.

* Don't hesitate to [ask](https://github.com/wolfgangw) if you have questions. Better yet: post problems to [the issues tracker](https://github.com/wolfgangw/digital_cinema_tools_distribution/issues) so everyone will benefit.

* Please [let me know](https://github.com/wolfgangw) how setup works for you. Thanks.
