This page will help a user get a basic usable emacs setup for using clojure.

## Installation

Delete existing .emacs.d directory and install emacs24

Download marmalade repository by running in an emacs buffer
```el
(require 'package)
(add-to-list 'package-archives
             '("marmalade" . "http://marmalade-repo.org/packages/"))
(package-initialize)
```
`M x package-refresh-contents`

`M x install-package RET paredit`

`M x install-package RET clojure-mode`

`M x install-package RET auto-complete`

`M x install-package RET nrepl`

[Hotkeys](https://github.com/kingtim/nrepl.el)

Put in .emacs
```el
(package-initialize)
(add-to-list 'load-path "/foo/bar/dj/src/emacs/")
(require 'dj)
```

## Resources

https://github.com/purcell/ac-nrepl

https://github.com/kingtim/nrepl.el

https://github.com/technomancy/clojure-mode

https://github.com/auto-complete/auto-complete
