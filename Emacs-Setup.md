This page will help a user get a basic usable emacs setup for using clojure.

## Installation

`sudo pacman -S emacs`

See https://github.com/bmillare/dj.etc

```bash
rm -rf ~/.emacs.d/elpa
mkdir ~/.emacs.d/elpa
```

In `.emacs`
```lisp
(package-initialize)
(add-to-list 'package-archives '("melpa-stable" . "http://stable.melpa.org/packages/") t)
```

Execute in an emacs buffer
```lisp
(package-refresh-contents)
(package-install 'paredit)
(package-install 'clojure-mode)
(package-install 'cider)
(package-install 'ac-cider)
(package-install 'undo-tree)
```

Put in `.emacs`. *For emacs beginners*: `.emacs` is your configuration file. You need to put this in the home directory if you are a Linux or mac user. If you are a windows user, the file should be in `C:\Users\foouser\AppData\Roaming`.