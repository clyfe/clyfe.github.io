---
title:  "Fiddle files in Emacs"
description: How to work with Clojure fiddle files in Emacs similarly to those in Calva
date:   2026-12-27 12:00:00 +0200
categories: emacs
tags: emacs clojure
---
Calva has a nifty feature called [fiddle files](https://calva.io/fiddle-files/). Let's implement it in Emacs.

We start by associating the fiddle extension with clojure mode in our init file. I use the new tree-sitter based mode, but if you use the older clojure-mode be sure to configure accordingly. Also you may want to add the `.fiddle` extension to your `.gitignore`.

```elisp
(add-to-list 'auto-mode-alist '("\\.fiddle\\'" . clojure-ts-mode))
```

What goes in a fiddle file? I usually pair it with a normal Clojure file by starting the fiddle file with these two lines:

```clojure
(require 'my.ns.pair :reload)
(in-ns 'my.ns.pair)

;; Here goes my fiddle code
```

The fiddle acts as an extension of it's pair. As such when I `cider-load-buffer` the pair gets loaded first.
