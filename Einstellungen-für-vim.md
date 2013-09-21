### Ansprechpartner

Manuel Zerpies E06

### `vim` anpassen zum Einhalten der Codingstyle-Richtlinien

Wer `vim` verwendet und die Parameter `tabstop` und `shiftwidth` nicht auf den Wert `2` gesetzt hat, der sollte seine `~/.vimrc` so anpassen, dass Dateien unter `~/.vim/ftplugin` automatisch eingebunden werden.

```vim
" ~/.vimrc
" ...
filetype plugin on
```

Im Verzeichnis `~/.vim/ftplugin` legt man sich dann eine Datei mit dem Namen `ruby.vim` an. Darin definiert man dann die für das Plattformprojekt geltenden Codingstyle-Richtlinien (Tabs entsprechen 2 Leerzeichen).

```vim
" ~/.vim/ftplugin/ruby.vim
set tabstop=2		" insert 2 spaces for one tab
set shiftwidth=2	" use 2 spaces for each step
set expandtab           " use spaces instead of tabs
```

Dadurch wird jede Ruby-Datei, die man mit `vim` bearbeitet automatisch mit den richtigen Codingstyle-Richtlinien bearbeitet.