When you're coming from another daily journal system, you might be used to having direct commands for "goto today", "goto next" or "goto previous".  Here you go:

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

Note that you can often use the built-in `org-node-seq-dispatch` to do the same thing.  For the [example sequence from this wiki](https://github.com/meedstrom/org-node/wiki/Configuring-node-sequences) that is keyed on "d", you can often use the dispatch:

- goto today by typing `d j RET`
- goto tomorrow by typing `d j + RET`
- goto yesterday by typing `d j - RET`
- browse forwards from here by spamming `n` as in "d n n n n ..."
- browse backwards from here by spamming `p` as in "d p p p ..."