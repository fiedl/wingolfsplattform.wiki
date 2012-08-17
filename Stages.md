Dies beschreibt die Stages der Plattform, d.h. die verschiedenen Versionen, die unterschieden werden und auch den git-Branches entsprechen:

1. **master**: Die laufende Wingolfsplattform, die alle Wingolfiten sehen können.
1. **testing-pub**: Das Test-System, das eine ausgewählte Nutzergruppe sehen kann, z.B. der Erlanger Wingolf + der Hallenser Wingolf.
1. **testing-aki**: Das Test-System, das nur der AK Internet sehen kann: http://wingolf.herokuapp.com
1. **development**: Die aktuell stabile Entwicklungsversion. 
1. **next**: In diesen Branch werden neue Feature-Branches zusammengeführt und getestet. Wenn sie stabil sind, werden sie sofort nach *development* gemerget.
1. **feature_branch**: Einzelne Features, die noch in der Entwicklung sind. Meist existieren mehrere Feature-Branches parallel.

Den aktuellen Stand kann man sich gut in der Netzwerk-Ansicht vor Augen führen:
https://github.com/fiedl/wingolfsplattform/network