[What is this?](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki)

### Ubuntu / Debian / Linux Mint / Raspbian / openSUSE

Open a terminal and run

`wget https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

Mind the `&&` in there. When finished run `exec $SHELL` and you're done.

### Fedora

Open a terminal and run

`curl -sLO https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

Mind the `&&` and the `sLO` switches (that's a capital `O`, not a zero).
When finished run `exec $SHELL` and you're done.

### Windows 10

* Activate 'Windows Subsystem for Linux' (WSL) in Control Panel > Programs > Turn Windows Features On or Off
* Install Ubuntu app from Microsoft Store and launch it. First time around you will be asked to enter a username and password
* Run `wget https://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup` (Mind the `&&` in there. When finished run `exec $SHELL` and you're done)

For some reason audio analysis hangs indefinitely on my windows system. So for the time being I'm using `dcp_inspect`'s option `--no-audio-analysis` (`--na`)

### Notes

* [How to keep up-to-date](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools#wiki-dct-update)
* First steps: See [How to use Digital Cinema Tools](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki/How-to-use-Digital-Cinema-Tools)

* On the first run you will be asked for your password. This is required to install some basic packages from distribution sources.

* When finished type `exec $SHELL` (mind the `$` in `$SHELL`) in the terminal and hit enter (setup will tell you to do that if required).

* Setup will install a couple of system-wide packages and will require root privileges to do that (it drops those privileges immediately after). Everything else will be installed into `~/.digital_cinema_tools`, neat and tidy. Don't mess around in there or you're on your own.

* Setup will take ~ 10 minutes on a 2-core machine, assuming a contemporary network connection (the longest step will be the ruby build, just hang on while it churns along). You don't have to stay around for that time. If required setup will ask early for your password, do its thing and finish off with a message telling you to run `exec $SHELL` (if required).

* On a Raspberry Pi, on the other hand, setup will take ~ 3 hours :)

* Setup needs to get a lot of stuff over the network, from a number of hosts, which can be [down](https://xkcd.com/908/) at any given moment. Apart from installing a bunch of distribution packages it will try and build some digital cinema-specific libraries and that can [fail](https://xkcd.com/376/), too. See the next bullet for what to do in that case.

* Setup will tell you about any errors and you can safely re-run it when, for example, your network is back up. Type `digital` and hit your `TAB` key (this will complete to `digital-cinema-tools-setup`) to run the setup script again.

* On a bad day `digital-cinema-tools-setup` will of course eat your cat. It's safe to assume though that the worst thing likely to happen is that parts of the digital cinema tools installation will simply not work. A growing number of people tell me it's working just fine. Your mileage may vary.

* Every now and then run `digital-cinema-tools-setup` to keep the installed tools up-to-date.

* Don't hesitate to [ask](https://github.com/wolfgangw) if you have questions. Better yet: post problems to [the issues tracker](https://github.com/wolfgangw/digital_cinema_tools_distribution/issues) so everyone will benefit.

* Please [let me know](https://github.com/wolfgangw) how setup works for you. Thanks.
