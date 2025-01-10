If you are coming from another daily-journal system such as org-roam-dailies, you might be used to having direct commands for "goto today", "goto next" or "goto previous".  Here you go:

```elisp
(defun my-goto-date ()
  (interactive)
  (org-node-seq--jump "d"))

(defun my-goto-today ()
  (interactive)
  (org-node-seq-goto "d" (format-time-string "%F")))

(defun my-goto-next-day ()
  (interactive nil org-mode)
  (org-node-seq--goto-next "d"))

(defun my-goto-prev-day ()
  (interactive nil org-mode)
  (org-node-seq--goto-previous "d"))
```

Note that these commands hardcode the sequence keyed on "d" -- [example sequence from this wiki](https://github.com/meedstrom/org-node/wiki/Configuring-node-sequences).  If you gave it a different key, edit the above accordingly.

Alternatively, you can ignore all the above and just use `org-node-seq-dispatch` to do the same thing:

- goto today by typing `d j RET`
- goto tomorrow by typing `d j + RET`
- goto yesterday by typing `d j - RET`
- browse forwards from here by spamming `n` as in "d n n n n ..."
- browse backwards from here by spamming `p` as in "d p p p ..."