* Install a recent [Ubuntu](http://www.ubuntu.com/download/ubuntu/download) (or another of the many Debian derivatives available). You can do this in a [Virtualbox](https://www.virtualbox.org/) (available for all 3 major platforms) or as multi-boot directly on your system (recommended).

* The setup will take ~ 10 minutes on a 2-core machine. The longest step will be the ruby build, just hang on while it churns along. To start setup open a terminal and type (or, rather, copy and paste it):

`wget http://git.io/digital-cinema-tools-setup && bash digital-cinema-tools-setup`

* When finished type `exec $SHELL` (and mind the _$_ in $SHELL) in the terminal and hit enter.

* We're done. You can start using [cinemaslides](https://github.com/wolfgangw/digital_cinema_tools/wiki/Cinemaslides), [dcp_inspect](https://github.com/wolfgangw/backports#readme) and [a bunch of other useful tools](https://github.com/wolfgangw/digital_cinema_tools/tree/master/encryption) now. Type `dcp` and hit your `TAB` key to immediately start getting used to tab completion. Without tab completion life is hell. Really.

PS: Well, we're kind of done:

* The setup script needs to get a lot of stuff over your network, from a number of hosts, which can be [down](http://xkcd.com/908/) at any given moment. Apart from installing a bunch of Debian/Ubuntu packages it will try and build some digital cinema-specific libraries and that can [fail](http://xkcd.com/376/), too.

* The setup script will tell you about any errors and you can safely re-run it when, for example, your network is back up. Type `digital` and hit your `TAB` key to run the setup script again.

* Please [let me know](https://github.com/wolfgangw) how setup works for you. Thanks.
