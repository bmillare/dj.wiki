This page will help a user get a basic usable emacs setup for using clojure.

## Installation

`sudo pacman -S emacs`

See https://github.com/bmillare/dj.etc

```lisp
(package-initialize)
(add-to-list 'package-archives '("melpa-stable" . "http://stable.melpa.org/packages/") t)
```

```lisp
(package-refresh-contents)
(package-install 'paredit)
(package-install 'clojure-mode)
(package-install 'cider)
(package-install 'ac-cider)
(package-install 'undo-tree)
```

Don't worry if you see a bunch of warnings, that's normal.

[Hotkeys](https://github.com/kingtim/nrepl.el)

Put in `.emacs`. *For emacs beginners*: `.emacs` is your configuration file. You need to put this in the home directory if you are a Linux or mac user. If you are a windows user, the file should be in `C:\Users\foouser\AppData\Roaming`.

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