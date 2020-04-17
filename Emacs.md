* [emacsでバックアップファイルを作らない。 - Qiita](https://qiita.com/emahiro/items/da60c24913998d857140)

```emacs-lisp
;;; *.~ とかのバックアップファイルを作らない
(setq make-backup-files nil)
;;; .#* とかのバックアップファイルを作らない
(setq auto-save-default nil)
```