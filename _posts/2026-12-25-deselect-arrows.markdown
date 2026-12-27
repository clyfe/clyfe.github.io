---
title:  "Deselecting in Emacs using arrows"
description: We change the default Emacs behavior when deselecting a region using left or right arrow.
date:   2026-12-25 10:00:00 +0200
categories: emacs
tags: emacs
---
If you select a region in Emacs and press left or right arrow key, unlike most CUA editors, the cursor will move left or right one letter, instead of moving all the way of the other side of the selection. Let's fix that with some advices around `left-char` and `right-char`.

```elisp
(defvar clyfe/shift-selection-just-deactivated-mark nil)

(defun clyfe/handle-shift-selection-before ()
  (if (and (not (and shift-select-mode this-command-keys-shift-translated))
           (eq (car-safe transient-mark-mode) 'only))
      (setq clyfe/shift-selection-just-deactivated-mark t)))

(defun clyfe/call-interactively-after (&rest _args)
  (if clyfe/shift-selection-just-deactivated-mark
      (setq clyfe/shift-selection-just-deactivated-mark nil)))

(defun clyfe/left-char-around (f &rest args)
  "If text selected, on pressing left arrow deselects and moves point to left of
  selection."
  (if clyfe/shift-selection-just-deactivated-mark
      (goto-char (min (mark) (point)))
    (apply f args)))

(defun clyfe/right-char-around (f &rest args)
  "If text selected, on pressing left arrow deselects and moves point to right
  of selection."
  (if clyfe/shift-selection-just-deactivated-mark
      (goto-char (max (mark) (point)))
    (apply f args)))

(advice-add 'handle-shift-selection :before #'clyfe/handle-shift-selection-before)
(advice-add 'call-interactively :after #'clyfe/call-interactively-after)
(advice-add 'left-char :around #'clyfe/left-char-around)
(advice-add 'right-char :around #'clyfe/right-char-around)
```
