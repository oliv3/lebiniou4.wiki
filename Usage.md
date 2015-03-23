# Prerequisites

We recommend you to download some configuration and data files, so you can have some material / demos to start with LeBiniou4.

Simply clone [the samples directory](https://github.com/oliv3/LeBiniou4-samples) and you're ready to go !

# Running LeBiniou

From the shell:

    $ lebiniou4

Depending on your window manager, you may run it from Applications>Multimedia>LeBiniou4

Command-line options:

* --size &lt;size> eg: --size 1024x768
* --config &lt;file> eg: --config ~/lebiniou4/myconfig.conf

If no options are given, a pop-up dialog will ask you to set a screen size and choose a configuration file. These settings will be saved for later runs.

* --check-config &lt;file>

Use this to check if your configuration file is OK

If you have the samples handy, run it like:

    $ lebiniou4 --size 640x480 --config ~/LeBiniou4-samples/mixer-1_track.conf
    $ lebiniou4 --size 640x480 --config ~/LeBiniou4-samples/mixer-2_tracks.conf
