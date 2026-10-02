[What is this?](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki)

### Omarchy / Arch Linux

Open a terminal and run setup as your normal user:

```sh
curl -fL https://git.io/digital-cinema-tools-setup -o digital-cinema-tools-setup && bash digital-cinema-tools-setup
```

Setup uses native repository packages, including `base-devel`, `mise`, `xerces-c`, `xmlsec`, `ffmpeg`, and `fd`. No AUR helper or AUR package is required. On Omarchy, missing packages are installed through `omarchy pkg add`; on Arch, through `sudo pacman -S --needed`.

Setup reuses Ruby 3.4.6 from mise, or asks mise to download a prebuilt Ruby if it is missing. It does not change mise's active/global Ruby selection or compile a private Ruby. Tool-specific gems and asdcplib live under `~/.digital_cinema_tools`; asdcplib is built there when needed. Open a new Bash terminal after installation to pick up the command path. If you use another shell, add `~/.digital_cinema_tools/.bin` to its `PATH`.

If a package cannot be installed, setup shows the package-manager error. Resolve that error and rerun setup.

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
- [Homebrew](https://brew.sh/), a nifty package manager for macOS

Open a terminal and run

`curl -fL https://git.io/digital-cinema-tools-setup -o digital-cinema-tools-setup && bash digital-cinema-tools-setup`

Setup runs with the Bash included in macOS; your interactive shell stays unchanged. Open a new terminal afterwards and run the tools from your configured shell (zsh or Bash). Setup adds only a marked PATH entry to the appropriate startup file. If you use a custom `ZDOTDIR`, export it before running setup.

The tools use an explicit Ruby launcher with isolated gems. Setup reuses its existing Ruby 3.4.6 or builds it under `~/.digital_cinema_tools` when absent; it does not change your Ruby manager or global Ruby selection.

### Fedora

Open a terminal and run

`curl -fL https://git.io/digital-cinema-tools-setup -o digital-cinema-tools-setup && bash digital-cinema-tools-setup`

### Updates

Run `digital-cinema-tools-setup --check-update` to check without installing. Run `digital-cinema-tools-setup` to update: it uses the latest published setup and matching tools in one run. There is no background polling.

If your installed setup does not recognize these options, download it once using the installation command above. Update checks need curl or wget and network access. Developers can use `--no-self-update` to run their local setup copy.

### Uninstall

Run:

```sh
digital-cinema-tools-setup --uninstall
```

Confirm with `y` to remove `~/.digital_cinema_tools` and recognized setup entries from recorded shell startup files, legacy `~/.bashrc`, and `~/.inputrc`. Any files saved inside the installation directory are removed too. Open a new terminal afterwards.

Shared system packages, mise-managed Rubies, user-edited shell entries, and unmarked `.gemrc` settings are left in place. No Ruby, network access, or sudo is needed to uninstall. A downloaded setup script also works: `bash digital-cinema-tools-setup --uninstall`.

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
