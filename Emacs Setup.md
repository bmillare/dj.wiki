This page will help a user get a basic usable emacs setup for using clojure.

## Installation

If it already exists, delete previous `.emacs.d` directory and install `emacs24`

Windows

Just [download](http://ftp.gnu.org/pub/gnu/emacs/windows/) and extract the emacs24 binary

Linux Ubuntu

```bash
sudo apt-get remove `apt-cache search emacs | awk '{print $1}'` --purge
sudo apt-get autoclean
sudo apt-get autoremove

sudo add-apt-repository ppa:cassou/emacs
sudo apt-get update
sudo apt-get install emacs-snapshot
```

Linux Debian

```bash
wget -q -O - http://emacs.naquadah.org/key.gpg | sudo apt-key add -
sudo nano -w /etc/apt/sources.list
# deb http://emacs.naquadah.org/ unstable/
# deb-src http://emacs.naquadah.org/ unstable/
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
(add-to-list 'package-archives '("melpa" . "http://melpa.milkbox.net/packages/") t)
(package-initialize)
```

*For emacs beginners*: You will need to execute the above code in an emacs buffer. This means moving the cursor after each code bock, and typing `C-x, C-e`. (`C-x, C-e` means type `Ctrl+x`, release, now type `Ctrl+e`). Another emacs specific notation is `M-x`, where `M` can be either the `alt` key, or `Esc`. If you use `Esc`, you can release the key before pressing the next letter. If you use `alt`, you must hold the key while pressing the next letter. Also `RET` means the return key (enter key).

`M x package-refresh-contents`

`M x package-install RET paredit`

`M x package-install RET clojure-mode`

`M x package-install RET cider`

`M x package-install RET ac-cider`

`M x package-install RET undo-tree`

Don't worry if you see a bunch of warnings, that's normal.

[Hotkeys](https://github.com/kingtim/nrepl.el)

Put in `.emacs`. *For emacs beginners*: `.emacs` is your configuration file. You need to put this in the home directory if you are a Linux or mac user. If you are a windows user, the file should be in `C:\Users\foouser\AppData\Roaming`.

```lisp
(package-initialize)
(add-to-list 'load-path "~/dj/src/emacs/")
(require 'dj)
```

Example complete .emacs file

```lisp

;;;;---------------------------------------------------------------------------
;; .emacs configuration file
;; author: Brent Millare
;;;;---------------------------------------------------------------------------

;; Load common defaults
(require 'cl)
(require 'site-gentoo nil t)
(package-initialize)
(add-to-list 'load-path "C:/Users/Brent Millare/dj/src/emacs/")
(require 'dj)
(global-undo-tree-mode)

;; Interface Color Scheme
(when window-system
  (add-to-list 'default-frame-alist '(background-color . "gray25"))
  (add-to-list 'default-frame-alist '(foreground-color . "gray85"))
  (add-to-list 'default-frame-alist '(cursor-color . "red3"))
  (add-to-list 'default-frame-alist '(mouse-color . "white")))

;; General Options
(setq auto-save-timeout 2000)
(setq make-backup-files nil)
(set-scroll-bar-mode 'right)
(setq x-select-enable-clipboard t)
(column-number-mode 1)
;;(tool-bar-mode 0)
;;(menu-bar-mode 0)
(tool-bar-mode 0)
(menu-bar-mode 0)
(setq inhibit-startup-screen t) 
(setq default-truncate-lines t)                         ;;Do not word wrap, act like nano -w
(ido-mode t)                                            ;;Auto completion for buffer/file searches
(define-key global-map (kbd "RET") 'newline-and-indent) ;;After newline, auto indent
(setq c-basic-offset 4)                                 ;;Spacing for indentation
(setq transient-mark-mode t)                            ;;Color selected regions
(setq mark-even-if-inactive t)                          ;;tradi style but still use color
(require 'uniquify)
(setq uniquify-buffer-name-style 'post-forward)
(global-set-key (kbd "C-c M-h") 'windmove-left)
(global-set-key (kbd "C-c M-l") 'windmove-right)
(global-set-key (kbd "C-c M-k") 'windmove-up)
(global-set-key (kbd "C-c M-j") 'windmove-down)

;; Colors for code
(custom-set-faces
  ;; custom-set-faces was added by Custom.
  ;; If you edit it by hand, you could mess it up, so be careful.
  ;; Your init file should contain only one such instance.
  ;; If there is more than one, they won't work right.
 '(font-lock-builtin-face ((t (:foreground "cyan" :weight bold))))
 '(font-lock-comment-face ((t (:foreground "LightPink"))))
 '(font-lock-constant-face ((t (:foreground "SpringGreen"))))
 '(font-lock-doc-string-face ((t (:foreground "SpringGreen"))))
 '(font-lock-function-name-face ((t (:foreground "wheat3"))))
 '(font-lock-keyword-face ((t (:foreground "SkyBlue" :bold t))))
 '(font-lock-preprocessor-face ((t (:foreground "SkyBlue"))))
 '(font-lock-reference-face ((t (:foreground "yellow"))))
 '(font-lock-string-face ((t (:foreground "SpringGreen"))))
 '(font-lock-type-face ((t (:foreground "orange1"))))
 '(font-lock-variable-name-face ((t (:foreground "yellow"))))
 '(font-lock-warning-name-face ((t (:foreground "DarkOrange")))))

(server-start)

(put 'downcase-region 'disabled nil)

```

Make sure you modify the `load-path` line so it works on your system.

## emacsclient with nautilus

```sh
cp /usr/share/applications/default.list ~/.local/share/applications/defaults.list 
grep 'gedit' /usr/share/applications/default.list >> ~/.local/share/applications/defaults.list 
# remove extra lines that are not related to text editing
# find replace gedit.desktop with emacsclient.desktop
# copy paste emacsclient.desktop from /usr/share/applications/ to ~/.local/share/applications and modify to your needs
```


## Resources

https://github.com/purcell/ac-nrepl

https://github.com/kingtim/nrepl.el

https://github.com/technomancy/clojure-mode

https://github.com/auto-complete/auto-complete