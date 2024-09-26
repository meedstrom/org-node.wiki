There is no built-in command for the equivalents of "goto today", "goto next" or "goto previous" in some other systems.  The series dispatch is the only command.  

Note that you can often use that dispatch to do the same thing.

E.g. for the default series keyed on "d", which is made to prompt you with `org-read-date`, you just type this in the dispatch.

- goto today by typing "d j RET"
- goto tomorrow by typing "d j + RET"
- goto yesterday by typing "d j - RET"

Anyway, that may be too long key sequence, so here are some commands that hardcode a specific series keyed on "d":

```elisp
(defun my-goto-date ()
  (interactive)
  (org-node--series-jump "d"))

(defun my-goto-today ()
  (interactive)
  (org-node-series-goto "d" (format-time-string "%F")))

(defun my-goto-next-day ()
  (interactive nil org-mode)
  (org-node--series-goto-next "d"))

(defun my-goto-prev-day ()
  (interactive nil org-mode)
  (org-node--series-goto-previous "d"))
```