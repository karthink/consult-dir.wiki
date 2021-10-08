Additional configuration

# Use consult-dir to switch directories in eshell

Here is a command to quickly switch directories in eshell that piggybacks on consult-dir:

![2021-10-08-165543_960x588_scrot](https://user-images.githubusercontent.com/8607532/136636122-b7d2072c-d090-4ea6-8d53-81822005e8ae.png)
[Demo](https://user-images.githubusercontent.com/8607532/136635900-2a18cf48-69f6-455b-82d3-bab45f14d80a.mp4)

It combines the existing consult-dir sources with eshell's cd history.

```elisp
(defun eshell/z (&optional regexp)
  "Navigate to a previously visited directory in eshell."
  (let ((eshell-dirs (delete-dups (mapcar 'abbreviate-file-name
                                          (ring-elements eshell-last-dir-ring)))))
    (cond
     ((and (not regexp) (featurep 'consult-dir))
      (let* ((consult-dir--source-eshell `(:name "Eshell"
                                                 :narrow ?e
                                                 :category file
                                                 :face consult-file
                                                 :items ,eshell-dirs))
             (consult-dir-sources (cons consult-dir--source-eshell consult-dir-sources)))
        (eshell/cd (substring-no-properties (consult-dir--pick "Switch directory: ")))))
     (t (eshell/cd (if regexp (eshell-find-previous-directory regexp)
                     (completing-read "cd: " eshell-dirs)))))))
```
