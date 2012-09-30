Delete existing .emacs.d directory and install emacs24

Download marmalade repository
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

https://github.com/purcell/ac-nrepl

Put in .emacs
```el
 (require 'ac-nrepl)
 (add-hook 'nrepl-mode-hook 'ac-nrepl-setup)
 (add-hook 'nrepl-interaction-mode-hook 'ac-nrepl-setup)
 (eval-after-load "auto-complete"
   '(add-to-list 'ac-modes 'nrepl-mode))
```