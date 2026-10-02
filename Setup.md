[What is this?](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki)

### Omarchy / Arch Linux

On **Omarchy**, first complete a normal system update:

```sh
omarchy update
```

Reboot if the updater requests it. Then open a terminal and run setup as your normal user:

```sh
curl -fL https://raw.githubusercontent.com/wolfgangw/digital_cinema_tools_distribution/master/digital-cinema-tools-setup -o digital-cinema-tools-setup
bash digital-cinema-tools-setup
```

On **plain Arch Linux**, run `sudo pacman -Syu` before the same download/setup commands.

Setup uses native repository packages, including `base-devel`, `ruby-build`, `xerces-c`, `xmlsec`, `ffmpeg`, and `fd`. No AUR helper or AUR package is required. On Omarchy, missing packages are installed through `omarchy pkg add`; on Arch, through `sudo pacman -S --needed`. Setup does not refresh package databases separately or perform a system upgrade. Keeping the system fully updated first avoids [unsupported partial upgrades](https://wiki.archlinux.org/title/System_maintenance#Partial_upgrades_are_unsupported).

Ruby 3.4.6 and asdcplib are built for these tools under `~/.digital_cinema_tools`. Allow time and disk space for compilation. Ruby launchers use that private runtime; setup does not change mise's Ruby selection, install gems into Arch's system Ruby, or add global rbenv initialization. Open a new Bash terminal after installation to pick up the command path. If you use another shell, add `~/.digital_cinema_tools/.bin` to its `PATH`.

If pacman reports stale mirrors, key/signature problems, a database lock, or conflicting files, resolve the normal system-update/package problem first and rerun setup. Do not use `pacman -Sy` alone, disable signature checking, or force overwrites to get past it. If a rolling update later breaks a locally built Ruby or asdcplib shared-library dependency, rerun setup to rebuild the affected tool.

### Ubuntu / Debian / Linux Mint / Raspbian / openSUSE

Open a terminal and run

`wget https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

### Windows 10

* Activate 'Windows Subsystem for Linux' (WSL) in Control Panel > Programs > Turn Windows Features On or Off
* Install the better [Terminal from Microsoft](https://www.microsoft.com/store/productId/9N0DX20HK701?ocid=pdpshare)
* Install [Ubuntu](https://www.microsoft.com/store/productId/9PDXGNCFSCZV?ocid=pdpshare), again from Microsoft Store, and launch it. First time around you will be asked to enter a username and password
* Run `wget https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

### macOS

Requirements:

- macOS Monterey (12) or higher
- Command Line Tools (CLT) for Xcode (run `xcode-select --install` in a terminal)
- `bash` shell (for the time being, until Setup kinks are ironed out)
- [Homebrew](https://brew.sh/), a nifty package manager for macOS

Open a terminal and run

`curl -sLO https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

When finished run `exec /bin/bash` and you're done. This will change your current shell to `bash` (run `exit` to return to your default shell). Note that this is merely a workaround until macOS support is integrated better (wip).

### Fedora

Open a terminal and run

`curl -sLO https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

### Notes

* [How to keep up-to-date](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools#wiki-dct-update)

* First steps: See [How to use Digital Cinema Tools](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools)

* On the first run you may be asked for your password. This is required to install some basic packages from distribution sources.

* On Debian/Ubuntu types of systems Setup will install a couple of system-wide packages and will require root privileges to do that (it drops those privileges immediately after). Everything else will be installed into `~/.digital_cinema_tools`, neat and tidy. Don't mess around in there or you're on your own.

* If you care to know what `xcode-select --install` installs on macOS systems, look at `/Library/Developer/CommandLineTools/usr/bin/`

* Setup will tell you about any errors and you can safely re-run it when, for example, your network is back up. Type `digital` and hit your `TAB` key (this will complete to `digital-cinema-tools-setup`) to run the setup script again.

* On a bad day `digital-cinema-tools-setup` will, of course, eat your cat. It's safe to assume though that the worst thing likely to happen is that parts of the digital cinema tools installation will simply not work. A growing number of people tell me it's working just fine. Your mileage may vary. [Let us know](https://github.com/wolfgangw/digital_cinema_tools_distribution/issues)

* Every now and then run `digital-cinema-tools-setup` to keep the installed tools up-to-date.

* Don't hesitate to [ask](https://github.com/wolfgangw) if you have questions. Better yet: post problems to [the issues tracker](https://github.com/wolfgangw/digital_cinema_tools_distribution/issues) so everyone will benefit.
