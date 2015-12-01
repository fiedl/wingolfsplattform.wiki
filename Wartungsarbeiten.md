## Ankündigung auf der Seite schalten

Um eine Ankündigung zu schalten, genügt es, in unserem Gitter-Kanal die Anweisung `fux announce` zu verwenden, beispielsweise:

> fux announce **Wartungsarbeiten**: Am 01.12.2015 werden ab 15:00 Uhr Wartungsarbeiten durchgeführt. Die Plattform ist dadurch für einige Stunden nur im Lese-Modus zu erreichen.

Die Ankündigung unterstützt Markdown.

Um die Ankündigung aufzuheben, einfach ein Leerzeichen als Parameter übergeben: `fux announce `.

## Lese-Modus

Im Lese-Modus erlaubt die Plattform Lese-Zugriffe, sperrt aber alle Schreib-Zugriffe. Dies ist nützlich, wenn Wartungsskripte umfangreiche Änderungen der Datenbank vornehmen, die nicht durch andere Schreibzugriffe gestört werden dürfen.

Aktivieren: `touch tmp/read_only_mode && service unicorn-wingolfsplattform restart`

Deaktivieren: `rm tmp/read_only_mode && service unicorn-wingolfsplattform restart`

## Wartungsmodus

Wenn auch keine Lesezugriffe erlaubt sein sollen, sondern nur ein Wartungshinweis angezeigt werden soll, kann der Wartungsmodus verwendet werden.

Aktivieren: `rake maintenance:start`

```
# Optionen:
rake maintenance:start
rake maintenance:start reason="Foo Bar"
rake maintenance:start allowed_ips="93.202.77.125"
```

Beenden: `rake maintenance:end`

Intern wird die Datei `tmp/maintenance.yml` verwendet, die auch händisch bearbeitet werden kann.

Hierfür wird das [turnout](https://github.com/biola/turnout)-gem verwendet. Siehe auch: [Trello](https://trello.com/c/TDHdlnZC/557-wartungs-modus).