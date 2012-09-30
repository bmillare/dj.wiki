# Detailed Walkthrough

The goal of this document is to help clojure beginners get up and
running.

## Installing Git

Git is the version control software we use to manage changes to our
sourcecode. I recommend watching [this video](http://vimeo.com/14629850)
for a good introduction.

1: Sign up for a github.com account.

2 **LINUX*: Install git via your package manager software.

Like `sudo apt-get install git`.

2 **MAC*: Install [git for mac](http://mac.github.com/)

2 **WINDOWS*: Install [git for mac](http://windows.github.com/)

## Installing leiningen

[leiningen2](https://github.com/technomancy/leiningen) provides the
majority of the functionality you need to use clojure in practice and
is a major building block of dj.

1 **LINUX**: You'll need to create a bin folder for all executables in
your PATH, e.g. In a terminal run `mkdir ~/bin` and `echo "PATH=$PATH:~/bin:" >> ~/.bashrc`

1 **WINDOWS**: You'll need to create a bin folder for all executables
in your PATH, e.g. In a terminal (open a terminal with hotkey Windows+R and type `cmd` and ENTER.)
Then in the terminal, type `mkdir /Users/<foouser>/bin`

1 **MAC**: You'll need to create a bin folder for all executables
in your PATH, e.g. In a terminal `mkdir /Users/<foouser>/bin` and `echo "PATH=$PATH:~/bin:" >> ~/.profile`

2 **LINUX/MAC**: Download the [install script](https://raw.github.com/technomancy/leiningen/preview/bin/lein)

2 **WINDOWS**: Download the [install script](https://raw.github.com/technomancy/leiningen/preview/bin/lein.bat)

Also you'll need to download [wget](http://users.ugent.be/~bpuype/wget/) and place it in your
`~/bin` directory

3: Change directories to the bin folder and run `lein self-install`.

## Installing dj

1 **LINUX**: in a terminal clone dj with `cd ~/; git clone https://github.com/bmillare/dj`

2 **MAC/WINDOWS**: Open the github app for MAC/WINDOWS and login.

3 **MAC/WINDOWS**: Login to github and go to the [dj page on github](https://github.com/bmillare/dj).

4 **MAC/WINDOWS**: Click the `Clone in Mac/Windows` button.

## Install launcher script

This will make it more convenient to launch a clojure repl. Let me
know if you have a better method for starting a leiningen repl in the
context of dj.

1 **LINUX/MAC**: Create a text file that looks something like so:

        #!/bin/sh
        cd ~/dj/
        lein repl

and put it in the `~/bin` directory

1 **WINDOWS: Create a text file that looks something like so:

        @echo off
	cd c:\Users\foouser\dj
        c:\Users\foouser\bin\lein.bat repl
        :EOF

Be sure to replace foouser with your actual user name.

## Build a 