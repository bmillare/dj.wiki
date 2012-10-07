This page will help a user get a basic usable emacs setup for using clojure.

## Installation

Delete existing .emacs.d directory and install emacs24

Linux

```bash
sudo apt-get remove `apt-cache search emacs | awk '{print $1}'` --purge
sudo apt-get autoclean
sudo apt-get autoremove

sudo add-apt-repository ppa:cassou/emacs
sudo apt-get update
sudo apt-get install emacs-snapshot
```

Mac

Until aquamacs better supports the features of emacs24, you'll have to install emacs24 via macports.

https://www.macports.org/install.php

http://wikemacs.org/wiki/Installing_Emacs_on_OS_X

http://batsov.com/articles/2011/10/09/getting-started-with-emacs-24/

Download marmalade repository by running in an emacs buffer

```lisp
(require 'package)
(add-to-list 'package-archives
             '("marmalade" . "http://marmalade-repo.org/packages/"))
(package-initialize)
```

`M x package-refresh-contents`

`M x package-install RET paredit`

`M x package-install RET clojure-mode`

`M x package-install RET auto-complete`

`M x package-install RET nrepl`

`M x package-install RET ac-nrepl`

[Hotkeys](https://github.com/kingtim/nrepl.el)

Put in .emacs

```lisp
(package-initialize)
(add-to-list 'load-path "~/dj/src/emacs/")
(require 'dj)
```

## Resources

https://github.com/purcell/ac-nrepl

https://github.com/kingtim/nrepl.el

https://github.com/technomancy/clojure-mode

https://github.com/auto-complete/auto-complete