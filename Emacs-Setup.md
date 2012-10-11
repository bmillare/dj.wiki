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

Example complete .emacs file

```lisp

;;;;---------------------------------------------------------------------------
;; .emacs configuration file
;; author: Brent Millare
;;;;---------------------------------------------------------------------------

;; Time .emacs startup time
(defvar *emacs-load-start* (current-time))

;; Load common defaults
(require 'cl)
(require 'site-gentoo nil t)
(package-initialize)
(add-to-list 'load-path "C:/Users/Brent Millare/dj/src/emacs/")
(require 'dj)
(add-to-list 'auto-mode-alist '("\\.cu$" . c-mode))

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

(custom-set-variables
  ;; custom-set-variables was added by Custom.
  ;; If you edit it by hand, you could mess it up, so be careful.
  ;; Your init file should contain only one such instance.
  ;; If there is more than one, they won't work right.
 '(eshell-save-history-on-exit t))

;; Startup
;;(ecb-minor-mode t)
;; (slime-setup)
(server-start)

;; Add final message so using C-h l I can see if .emacs failed
(message "My .emacs loaded in %ds" (destructuring-bind (hi lo ms) (current-time)
                                     (- (+ hi lo) (+ (first *emacs-load-start*) (second *emacs-load-start*)))))

(put 'downcase-region 'disabled nil)

```

## Resources

https://github.com/purcell/ac-nrepl

https://github.com/kingtim/nrepl.el

https://github.com/technomancy/clojure-mode

https://github.com/auto-complete/auto-complete