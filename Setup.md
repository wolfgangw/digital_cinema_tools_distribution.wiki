[What is this?](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki)

### Ubuntu/Debian

Open a terminal and run

`wget http://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

When finished run `exec $SHELL` and you're done.

### Fedora

Open a terminal and run

`curl -sLO http://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

Mind the `sLO` switches (that's a capital `O`, not a zero).
When finished run `exec $SHELL` and you're done.

### Notes

* On the first run you will be asked for your (root) password. On Ubuntu systems this is your user password. On other Debian-based systems this would be, well, root's password.

* When finished type `exec $SHELL` (mind the `$` in `$SHELL`) in the terminal and hit enter (setup will tell you to do that if required).

* Setup will install a couple of Debian/Ubuntu packages and will require root privileges to do that (it drops those privileges immediately after). Everything else will be installed into `~/.digital_cinema_tools`, neat and tidy. Don't mess around in there or you're on your own.

* Setup will take ~ 10 minutes on a 2-core machine, assuming a contemporary network connection (the longest step will be the ruby build, just hang on while it churns along). You don't have to stay around for that time. If required setup will ask early for your (root) password, do its thing and finish off with a message telling you to run `exec $SHELL` (if required).

* If you don't have a Ubuntu/Debian system: Install one, it's easy.

    * Install a recent [Ubuntu](http://www.ubuntu.com/download/ubuntu/download) (or another of the many Debian derivatives available).

        * You can do this in a [Virtualbox](https://www.virtualbox.org/) (available for all 3 major platforms)

        * or as multi-boot directly on your system (recommended).

* You can start using [cinemaslides](https://github.com/wolfgangw/digital_cinema_tools/wiki/Cinemaslides), [dcp_inspect](https://github.com/wolfgangw/backports#readme) and [a bunch of other useful tools](https://github.com/wolfgangw/digital_cinema_tools/tree/master/encryption) now. Type `dcp` and hit your `TAB` key to immediately start getting used to tab completion. Without tab completion life is hell. Really.

* Setup needs to get a lot of stuff over the network, from a number of hosts, which can be [down](http://xkcd.com/908/) at any given moment. Apart from installing a bunch of Debian/Ubuntu packages it will try and build some digital cinema-specific libraries and that can [fail](http://xkcd.com/376/), too.

* Setup will tell you about any errors and you can safely re-run it when, for example, your network is back up. Type `digital` and hit your `TAB` key (this will complete to `digital-cinema-tools-setup`) to run the setup script again.

* Don't hesitate to [ask](https://github.com/wolfgangw) if you have questions. Better yet: post problems to [the issues tracker](https://github.com/wolfgangw/digital_cinema_tools_distribution/issues) so everyone will benefit.

* Please [let me know](https://github.com/wolfgangw) how setup works for you. Thanks.
