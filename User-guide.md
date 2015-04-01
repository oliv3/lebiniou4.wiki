# Prerequisites

We recommend you to download some configuration and data files, so you can have some material / demos to start with LeBiniou4.

Simply clone the [samples directory](https://github.com/oliv3/LeBiniou4-samples) and you're ready to go !

# Running LeBiniou

From the shell:

    $ lebiniou4

In your window manager menus: Applications => Multimedia => LeBiniou4

Command-line options:

* --size &lt;size> eg: --size 1024x768
* --config &lt;file> eg: --config ~/lebiniou4/myconfig.conf
* --full-screen
* --check-config &lt;file> : check if your configuration file is OK

When you have downloaded the samples, start it like this:

    $ lebiniou4 # A GUI will start to choose your configuration. These settings will be saved for later runs.
    $ lebiniou4 --size 640x480 --config ~/LeBiniou4-samples/mixer-1_track.conf
    $ lebiniou4 --size 640x480 --config ~/LeBiniou4-samples/mixer-2_tracks.conf