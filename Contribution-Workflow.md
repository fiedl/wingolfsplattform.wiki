1. Die aktuelle stabile Entwicklungsversion lebt im Branch `origin/development`. 
1. Wenn man ein neues Subprojekt beginnt, wird von diesem Branch abgezweigt. Jedes Subprojekt lebt in einem Topic-Branch.
```bash
$ git pull origin development
$ git checkout -b deine_initialen/dein_topic development
```
Ein Beispiel für `deine_initialen/dein_topic` wäre `jr/fix_authentication`.
1. Wenn dieses Topic fertig ist, holt sich der Topic-Entwickler die aktuelle Version des `next`-Branches und merget lokal in diesen Branch. Wenn alles läuft, wird `next` gepusht. 
```bash
$ git fetch origin next
$ git checkout next
$ git merge deine_initialen/dein_topic
$ git push origin next
```
1. Nachricht an die übrigen Entwickler und den Maintainer (Fiedl), damit getestet und nach `development` gemerget werden kann.
1. Nun prüfen die anderen, ob bei ihnen der `next`-Branch auch läuft. Wenn ja, merget der Maintainer (Fiedl) `next` nach `development` (fast-forward), womit `development` wieder auf dem aktuellen stabilen Stand ist. (-> 1.)
```bash
$ git pull origin development
$ git pull origin next
$ git checkout development
$ git merge next
$ git push origin development
```