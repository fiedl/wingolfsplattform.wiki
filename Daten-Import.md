
## Datenquelle

In das neue System sollen die Daten der bisherigen Plattform der Firma **Netenviron** übertragen werden. Hierfür wurde im Januar 2012 ein entsprechendes Format vereinbart. Ein entsprechender Test-Export liegt Fiedlschuster vor. Sobald die tatsächliche Datenmigration erfolgen kann, wird ein aktualisierter, aber formatgleicher Export von Netenviron vorgenommen. Dies wird vermutlich etwa 400 EUR kosten. Ansprechpartner seitens Netenviron ist Frau Petrichenko.

Die Daten sind auf dem Server in das Verzeichnis `/var/wingolfsplattform/import/netenviron_data` zu kopieren, bevor der Import-Vorgang gestartet wird.

## Import-Vorgang

Für den Daten-Import sind einige `rake`-Tasks vorgesehen, die auf dem Server aus dem Verzeichnis `/var/wingolfsplattform` heraus ausgeführt werden müssen.

### Benutzer-Import

```bash
$ bundle exec rake import:users 
```

## Nachverarbeitung der Daten

### Geocoding

Zur Darstellung der Adressdaten ist eine Geokodierung der Daten durch einen externen Service (Google API) erforderlich. Im weiteren Betrieb werden die Anfragen an diese API vorgenommen, wannimmer sie anfallen, wenn also neue Adressdaten auf einer Karte angezeigt werden sollen oder etwa ein BV bestimmt werden soll.

Nach einem Datenimport jedoch liegen gewöhnlich sehr viele neue Adressdaten vor. Damit längere Wartezeigen im Betrieb oder ein Fehler aufgrund einer Quotenüberschreitung der API vermieden wird, sollte die Geokodierung der neuen Adressdaten nach dem Import von Hand ausgelöst werden.

```bash
$ bundle exec rake bulk_geo_coding:all
```
