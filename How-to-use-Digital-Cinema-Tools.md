* [dcp_inspect](#dcp-inspect)
    * [How to validate and inspect a DCP](#dcp-inspect-basic)
    * [Tips](#dcp-inspect-tips)
    * [How to read and interpret dcp_inspect's error messages](#dcp-inspect-errors)
    * [How to control dcp_inspect's verbosity](#dcp-inspect-verbosity)
    * [How to use dcp_inspect's exit codes](#dcp-inspect-exit-codes)
* [kdm-decrypt.rb](#kdm-decrypt)
    * [How to decrypt a KDM's content](#kdm-decrypt)
* [Miscellaneous](#misc)
    * [Dolby's CP650/750 Main Fader Knob and how to adjust for 7.0](#db-adjust-for-dolby-fader-ref)
    * [How to keep digital cinema tools up-to-date](#dct-update)

---
<a name="dcp-inspect"/>

## [dcp_inspect](https://github.com/wolfgangw/backports#readme)

<a name="dcp-inspect-basic"/>

### How to validate and inspect a DCP with [dcp_inspect](https://github.com/wolfgangw/backports#readme)

Run

```bash
dcp_inspect DCP_TEST
```

for a full-blown report about the package in `DCP_TEST`. See [Examples](https://github.com/wolfgangw/backports/wiki/Example-output-from-dcp_inspect) for more.

<a name="dcp-inspect-tips"/>

### Tips

* Use the ```--logfile``` option to make [dcp_inspect](https://github.com/wolfgangw/backports#readme) write a full log to a file. If requested the logfile will contain all of [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s messages, independent from the verbosity level you've set with ```-v``` or ```--verbosity```.

* How to set up autolog: [dcp_inspect](https://github.com/wolfgangw/backports#readme) can - apart from the standard logfile output you request with the ```--logfile <path>``` option - automatically generate a logfile for each run. Add these 2 lines to your ```.bashrc```:

```bash
export DCP_INSPECT_DIR=$HOME/dcp_inspect # This is an example location
export DCP_INSPECT_AUTOLOG=true
```

The generated autolog filenames will be composites of path elements, time info, app version and a random string, in order to generate unique autolog files for every inspection run, e.g.

```bash
___home___lu___dcps___Foo_FTR_F_EN-XX_NR_51_2K_STD_20200311_FAC_SMPTE_OV_2025-12-18-11-32-21-01-00_v120251218_80a1.dcp_inspect
```

If you want autolog filenames according to your inspection arg, so that e.g.
`dcp_inspect Foo_FTR_F_EN-XX_NR_51_2K_STD_20200311_FAC_SMPTE_OV`
would result in an autolog filename
`Foo_FTR_F_EN-XX_NR_51_2K_STD_20200311_FAC_SMPTE_OV`
you can add another line to your `.bashrc`:

```bash
export DCP_INSPECT_AUTOLOG_NAME_IS_BASENAME=true
```

Just make sure to be aware of the implications and pitfalls.

* When run without any options [dcp_inspect](https://github.com/wolfgangw/backports#readme) will perform full-on integrity checks, including the costly hash checks. Meaning it will have to churn through dozens if not a couple hundreds of Gigabytes. That takes time. Sometimes all you want is a quick overview of what the compositions in a package are made up of. In that case use the ```--no-hash```option:

```bash
dcp_inspect --no-hash DCP_TEST
```

* Use the ```--hash-limit``` option when you can't afford to spend an hour on checking large assets but still would like to check as much as possible (CPLs, sound assets, subtitle trackfiles, fonts and images):

```bash
dcp_inspect --hash-limit 10GB DCP_TEST
```

Here [dcp_inspect](https://github.com/wolfgangw/backports#readme) will skip hash checks for assets which are bigger than 10 GB. Use a number and an optional symbol (```KB```, ```MB```, ```GB```) to set the limit. Thanks to Mattias Mattsson for suggesting the feature.

* Standalone version packages might not include some or all of the assets a VF CPL references. If run on the VF package alone [dcp_inspect](https://github.com/wolfgangw/backports#readme) will report errors regarding these missing assets. If you have the OV and the VF package sitting next to each other you can use the ```--as-asset-store``` option to merge all mapped assets and check if the VF references will be satisfied:

```bash
dcp_inspect --as-asset-store DCP_TEST
```

* Run [dcp_inspect](https://github.com/wolfgangw/backports#readme) in a wide terminal. It prints some long lines and reading these in a 80x24 sized terminal is no fun at all. E.g. I use a fullscreen 200x50 terminal.

<a name="dcp-inspect-errors"/>

### How to read and interpret [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s error messages

There are 2 answers: One is short and simple. The other is not short and a little less simple.

#### Here's the short answer:

* [dcp_inspect](https://github.com/wolfgangw/backports#readme) will essentially produce 3 types of messages: Errors, hints and info. Errors you want to deal with, take back to your authoring system vendor or trigger in-house procedures' checks. Hints are mostly informational but with an edge. Read them and and pick whatever you can to maybe amend authoring procedures (e.g. package and composition naming). Info is purely informational.

* If you get Schema errors go ask the authors/vendors of the DCP authoring tool to fix those. The examined package might still play fine on a digital cinema system. But you can't rely on it.

* All other errors will quite likely mean that the examined package won't play. Go ask the packager to fix these issues.

#### Here's the long answer:

Depending on your point of view a DCP (Digital Cinema Package) is either simple or complex: A bunch of files is mapped to numbers, collected and listed in a package and referenced by a playlist. Digital cinema systems will do their best to extract all critical information whenever a user hits _Play_. Elegant and simple indeed, no rocket science involved.

But of course, as with many apparently simple systems, _le bon Dieu est dans le détail_:

DCP trackfiles (pictures, sound, timed text) are wrapped in a thoroughly specified MXF container variant. Every bit, every number, every index entry in there has to be just right. The widely used [asdcplib](http://www.cinecert.com/asdcplib/) will hide away all the gory details. But once implementors steer off that track results might be up for grabs.

The descriptive infrastructure used in a DCP is written in XML. XML is a very flexible language and [there is more than one way to say](http://en.wikipedia.org/wiki/There%27s_more_than_one_way_to_do_it) whatever you want to express with it. Flexibility can turn into quicksand fast, though. Thus the inventors came up with Document Type definitions and later on [XML Schema](http://www.w3.org/TR/xmlschema-1/) which allow to constrain any given XML template. The XML infrastructure used in digital cinema is well-defined through a set of XML Schema definitions and that should be the end of that story.

Alas, it ain't that easy: One can think of the development of digital cinema up to this day as one huge transition. Early systems went out to the field while the required standards were not complete/balloted/published yet. Once out there those systems had to be upgraded whenever significant spec changes occurred (if possible at all). On the other hand the specification process had to keep legacy systems in mind whenever the standards in progress were amended and modified. It is a fascinating bootstrapping process (some call it _a scary ride_). And it really is quite an impressive achievement that we have the (mostly) working systems we have today.

This back and forth led to a bouquet of implementation variants, quirks and bad habits, though: Some systems will validate XML/MXF laxly or not at all and accept all kinds of creative packages (with undefined results). Others will do full validation and reject problematic packages entirely. Some systems will fail the intended validation in part, some in large parts.

Some packaging facilities have collected all those quirks and oddities and turned them into bad habits. They are cherishing their collection of _trade secrets_ and produce packages that won't match specifications, won't pass XML Schema validation and yet play fine on most installations.

_So what's the big deal then?_, you may ask. And here's what:

The only thing we can rely upon is a mid- to long-term convergence of all digital cinema systems towards full specifications compliance. That goes for authoring systems as well as playback systems. We are not there yet, not by a long shot. We will get there. But in order to achieve it we must insist on correct implementations down to the most minute details -- even if our DCPs ingest and playback just fine on any given legacy system.

Please help by taking [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s error messages back to the authors of your DCP authoring system. Bug them about these issues, urge them to fix and amend whatever they can.

See the short answer above for how to deal with [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s errors, hints and info. 

<a name="dcp-inspect-verbosity"/>

### How to control [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s verbosity

The default verbositiy level of [dcp_inspect](https://github.com/wolfgangw/backports#readme) is quite chatty. If you don't care for lots of UUIDs etc. flashing by use `--v info` (or `--verbosity info`). Other options are `quiet`, `errors`, `hints`, `debug` or `cpl`. Specify multiple cutouts like '-v errors,info' (Default: debug)

```bash
dcp_inspect DCP_TEST -v info
```

[dcp_inspect](https://github.com/wolfgangw/backports#readme) will return proper exit codes so you can include it in scripted environments like automated testing ([How to use dcp_inspect's exit codes](#dcp-inspect-exit-codes)). Use `-v quiet` and check `$?`.

See [Example output from dcp_inspect](https://github.com/wolfgangw/backports/wiki/Example-output-from-dcp_inspect) for more.

<a name="dcp-inspect-author-verbosity"/>

### How to control [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s author's verbosity

Every once in a while [Lu](http://wolfgangw.github.com/lu.html) tells me to shut it.

<a name="dcp-inspect-exit-codes"/>

### How to use [dcp_inspect](https://github.com/wolfgangw/backports#readme)'s exit codes

Script exit codes are useful when you need to run a tool in conjunction with other tools and control flow based on the results. [dcp_inspect](https://github.com/wolfgangw/backports#readme) will return these exit codes:

* 0 : No errors in the examined DCP(s)
* 1 : Errors in the examined DCP(s)
* 2 : No argument given (Running [dcp_inspect](https://github.com/wolfgangw/backports#readme) without argument)
* 3 : Too many arguments given ([dcp_inspect](https://github.com/wolfgangw/backports#readme) will accept exactly 1 argument: a directory on your filesystem)
* 4 : Argument is not a directory

and

* 5 : XML Catalog not found
* 6 : XSD Store not found

The latter 2 shouldn't occur but if they do your installation is borked. Rerun `digital-cinema-tools-setup` to repair.

Then there are

* 7 : The argument for the --hash-limit option is invalid. See dcp_inspect --help
* 8 : Could not write logfile
* 9 : File access error
* 10 : Requested logfile exists and [dcp_inspect](https://github.com/wolfgangw/backports#readme) refuses to overwrite (Use --overwrite-logfile or -L to overwrite)
* 11 : Failed to load a required ruby gem
* 12 : Required shell command not found

The next three are related to autolog (export DCP_INSPECT_AUTOLOG=true and set DCP_INSPECT_DIR to a writable location to have [dcp_inspect](https://github.com/wolfgangw/backports#readme) automatically write a logfile to that location for every run):

* 13 : Autolog requested but DCP_INSPECT_DIR is not set
* 14 : Could not write to DCP_INSPECT_DIR
* 15 : Could not write autolog

<a name="kdm-decrypt"/>

## kdm-decrypt.rb

### How to decrypt a KDM's content

Run

```bash
kdm-decrypt.rb <path to KDM file> <path to RSA private key file>
```

where `<path to KDM file>` would be the path to the KDM generated above. This will of course only work [if you targeted the KDM at your own public key certificate](#cinemaslides-kdm) (`$CINEMACERTSTORE/leaf.signed.pem` in this case).

Like always with long paths or filenames: Use tab completion in your terminal to avoid typos (never ever literally type in a UUID, one of those long numbers which will show up in digital cinema filenames): Type `k_` and hit `TAB` to let bash automatically complete to the KDMs (long) filename.

<a name="misc"/>

## Miscellaneous

<a name="db-adjust-for-dolby-fader-ref"/>

### Dolby's CP650/750 Main Fader Knob and how to adjust for 7.0

Cinema theater sound systems are setup such that rotating the Dolby CP650/750 Main Fader Knob to 7.0 will result in suitable sound pressure levels -- provided the input audio yields correct levels. Here's a crucial part of the PA and room calibration: Feed -20 dBFS pink noise into the system and adjust amplifiers until you measure 85 dBC SPL in a chosen spot in the room (while the Main Fader Knob is rotated to 7.0).

The Dolby CP650/750 Main Fader Knob ranges from 0.0 (-90 dB) to 10.0 (+10 dB). At 7.0 the system will apply 0 dB attenuation/amplification. There are 2 linear parts with different slopes, joined by a knee at 4.0 (-10 dB)

When you test in a cinema and find that you have to rotate the Main Fader Knob to something other than 7.0 in order to get suitable volume you may want to adjust your audio's levels. Using [db_adjust_for_dolby_fader_ref.rb](https://github.com/wolfgangw/digital_cinema_tools_distribution/blob/master/db_adjust_for_dolby_fader_ref.rb) will tell you by how much. E.g.

```bash
$ db_adjust_for_dolby_fader_ref.rb --input 4.5
Dolby CP650/750 fader: You want to play at 7.0 (0.000 dB attenuation)
Dolby CP650/750 fader: You're actually playing at 4.5 (-8.333 dB attenuation)
Dolby CP650/750 fader: In order to achieve 7.0 fader setting change levels by -8.333 dB
```

Run ```db_adjust_for_dolby_fader_ref.rb --help``` for usage notes.


<a name="dct-update"/>

### How to keep [digital cinema tools](https://github.com/wolfgangw/digital_cinema_tools_distribution/wiki) up-to-date

Run

```bash
digital-cinema-tools-setup
```

in a terminal. Setup runs the latest published installer and installs its matching tool revision in the same run. To check without installing, run `digital-cinema-tools-setup --check-update`.

If your setup does not recognize `--check-update`, download the latest script once using the [Setup instructions](Setup).

I don't do point releases so you want to update every once in a while to get the latest and greatest.
