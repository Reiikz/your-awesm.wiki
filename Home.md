# **YOUR** **AWE**some **S**tarbound **M**anager  ---  **YOUR-AWESM**

## What is it?

YOUR-AWESM is a BASH written and tested (may run on other POSIX compliant shells, feel free to request compatibility).

YOUR-AWESM takes care of launching/stopping a starbound server within a screen, with the added bonus of being able to install modpacks directly from a steam workshop link and also through individually specified steam workshop content id's, and through the combination of YOUR-AWESM with cron and systemd you can set up an auto update enabled server that starts up with the OS.

## How to run it?

**The current YOUR-AWESM stable release requires some bash script editing to get running, but this is soon to be changed to a proper cli application.**

**If you know how to install and run steamcmd already, skip over to the section that says running the script.**

YOUR-AWESM targets debian based distributions, and it's official support is for and testing done in Debian Stable at the time of release.

To run YOUR-AWESM you only need the script called `star-server` in the main repository.

Before getting our hands dirty we need to make sure we've done a couple things.

YOUR-AWESM has some dependancies that need to be satisfied, respectively;
* the screen command
* the wget command
* the steamcmd steam command line client

since steamcmd is a 32 bit application 64 bit users will need to enable 32 bit support if they haven't already, on Debian based distributions this is done with the next command:

`sudo dpkg --add-architecture i386`

the next step is to make sure we have the **non-free** repository section since steam is not free software.

you can find your repository list by using the next command:

`sudo nano /etc/apt/sources.list`

add the word **non-free** at the end of your respository URI if it's not already there, it should look something like this:

`deb http://deb.debian.org/debian bullseye main contrib non-free`

`deb-src http://deb.debian.org/debian bullseye main contrib non-free`

once that's done hit ctrl+x and save nano is gonna tell you how to in the bottom corner of the terminal.

now we need to update the repository cache with the command:

`sudo apt update`

next up we install the script's dependancies:

`sudo apt install steamcmd wget screen`

everything should install nicely, if not check your stepts.

next up we install starbound, to do that we need to login into steam using steamcmd, and we're going to install starbound and not the dedicated server because the dedicated server is included with the game and it is the same version as the game but the dedicated server is one version behind.

to start up steam:

`steamcmd`

this is gonna drop us in a subshell once it's done that should give us a prompt like this:

`Steam>`

on that prompt type:

`login <your account username>`

obviously replace the entire _"\<your account username>"_ with whatever the steam username you use to log in is.

you need to log in with an account that owns starbound to install it, but once it's done the script will log in anonymously ;).

once you've logged into your accound type the following command:

`app_update 211820 verify`

**211820** is the appid of starbound this is going to install starbound.

once it's done you can exit out of steam with the `quit` command, this will automatically log you off too.

## How to actually run it?

Once you've installed starbound, steamcmd, screen and wget you need to edit a couple variables on the script itself, remember the `star-server` one, the others are just utilities for development.

open the script on your favourite text editor and comence the configuration, before tho it's important to point out that ANY text after the line that says _"# ~~~~~~~~~~~~~~~~~~~~~~~ SCRIPT STARTS HERE"_ is the actual code and messing with it without some basic programming knowledge may result in it not working. However this is free software you're free to touch anything if you wish ;).

_lines starting with "#" are comments and will not be read by the interpreter as code._

the variables:

`TIMEOUT=30`

`LOGIN_TIMEOUT=60`

`SLEEP=60`

have default values that work well in most cases, if you feel the need to change them here's what they do:

* `TIMEOUT` is the time that it waits in seconds before assuming the server is locked up and kills it when the stop command is called. 30s is plenty since starbound servers typically shut down in about 10 seconds at most even with 100+ mods.
* `LOGIN_TIMEOUT` is a legacy variable, doesn't have use.
* `SLEEP` is the time in seconds the script speends sleeping before checking on the server to see if it's still up. Too low of a value will result in high CPU usage and too high of a value will result in the script taking a long time to realise it when the server crashes.

`SCREEN_NAME` is the name of the screen on which the server is going to be run, this can be whatever you want although you should avoid special characters and spaces. use "_" instead, for example: `SCREEN_NAME="My_Awesome_Starbound_server"`.

`WORKING_DIR` should be set to the absolute path of the starbound "linux" folder, usually located inside the starbound root directory, steam usually installs starbound in one of these locations:

* ~/.steam/steam/steamapps
* ~/.steam/steam/SteamApps
* ~/.steam/debian-installation/steamapps

RUN_SCRIPT either a script to launch starbound or the server executable itself in which case it should be set to: `RUN_SCRIPT="./starbound_server"`

these should be set to the service name you plan on giving to the starbound server.

`SERVICE_STOP="systemctl stop <service name>"`

`SERVICE_START="systemctl start <service name>"`

`SERVICE_RESTART="systemctl start <service name>"`

if you don't need the starbound server as a system wide service they should be set as:

`SERVICE_STOP="$0 stop"`

`SERVICE_START="$0 start"`

`SERVICE_RESTART="$0 stop ; $0 start"`


`USERNAME` should be the user that is going to run the starbound server, if you don't know your username you can verify it with the command: `whoami`, for example: `USERNAME="JhonSmith"`

`ON_0_MODS` can be set to either `skip` or `crash`, `skip` skips the mod update if it fails to retrieve them, crash does what you expect.

Now that you've setup the script is time to put it in a sensible location, I would recommend the directory `/usr/local/bin` if you want the script to be accessible by all users so they can manage the server if they have sudo privileges, otherwise the script can be kept in any random location you want, just make sure it has porper permissions (755) you can do this by running `chmod 755 star-server`, you are now, ready to go!.

## How to use it?

Here's a breakdown of every single option in the script:

### demonize

`star-server demonize` summons satan to your server... kidding, what it actually does is launch the server normally but keep the prompt until it's closed or crashed, this is useful for integration with systemd and not really useful for standalone setups.

### start
`star-server start` starts up the server

**it's important to note that this function should not be called when dealing with a systemd handled setup**

### stop
`star-server stop` stops the server

**it's important to note that this function should not be called when dealing with a systemd handled setup**

### update

`star-server update <modpack URL>` it takes in a steam workshop modpack url and installs it/updates it

symlinks are used to link up mods unless --cp is specified

### unlink

`star-server unlink` removes all mods from the mods folder, does not delete them from steam

### relink

`star-server relink` removes all mods from the mods folder and links them up again, does not delete them from steam

symlinks are used to link up mods unless --cp is specified

### reset-universe

`star-server reset-universe` renames the universe folder, therefore the starbound server creates a new one, does not delete the old one.

### hook-log

`star-server hook-log` runs tail -f on the current starbound server logfile allowing you to see it in real time without attaching the screen the server is running on, so you can safely do ctrl+c

### get-last-log

`star-server get-last-log` does what you expect.

### get-all-logs

`star-server get-all-logs` as previous but instead you get all the logs into the current directory instead of just the last one

### config

`star-server config` runs nano on the starbound server config

### sbdir

`star-server sbdir` shows you the starbound directory's absolute path

### --boring

when combined with other option it turns off color coding, so you can pipe the output of the script into a file without ending with stuff like "\e[33" in it

### --delete-workshop

when combined with the update option it deltes the workshop contents before performing the installation/update of the mods

### --start

when combined with the update command causes the server to start up right after it's been updated

### --stop

when combined with the update command causes the server to stop when mods are updated, this is recommended since it's not really a good idea to update mods on the fly

### --restart

same as combining --stop and --start

### --dry-run

when combined with update it will do every step but won't actually run steamcmd to update the mods

### --cp

when combined with update or relink causes to make copies of the mods instead of symbolic links

### --mod

expects a workshop content id right after it, allows you to add extra mods to a modpack