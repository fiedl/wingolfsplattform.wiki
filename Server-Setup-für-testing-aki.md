# Server-Setup für testing-aki

Um auch denjenigen Mitgliedern des AK Internet, die keine lokale Entwicklungsumgebung aufgesetzt haben, die Möglichkeit zu geben, die Plattform zu testen, wurde ein entsprechender Test-Server aufgesetzt. 

Dieser Artikel dokumentiert den Vorgang, damit die Erfahrungen für den Setup des Produktionsservers verwendet werden können. 

## Test-Umgebung

Die Test-Plattform ist zu erreichen unter:
http://ruby.deiszner.de:3000/users/

HTTP-Benutzer: `aki`, Passwort: `deleted-string`

Diese Umgebung stellt den Stand des Branches [testing-aki](https://github.com/fiedl/wingolfsplattform/tree/testing-aki)
dar.

**Achtung**: Wenn der "Server nicht gefunden" werden kann: @Sebastian Deißner:
Als `rubyuser` einloggen, in das Verzeichnis der Wingolfsplattform gehen unter `/home/rubyuser/*wingolfsplattform*/`, dort `rails server` ausführen und den Prozess laufen lassen, solange ihr ihn braucht.

## Maschine und Betriebssystem
    # uname -a
    Linux myhost 3.0-ARCH #1 SMP PREEMPT Wed Aug 17 20:24:07 UTC 2011 i686 GNU/Linux

## Grundlegender WebRick-Setup

### Zugang

    $ ssh root@ruby.deiszner.de
    # su rubyuser

Das Passwort ist bei Deißner oder Fiedlschuster zu erfragen.

### System-Update vor dem Setup 

    # pacman -Syyu
    # pacman -S filesystem --force
    # mv /etc/profile.d/locale.sh /root/etc-profile-d-locale-sh-deak
    # pacman -Su

### MySQL

    # pacman -S mysql
    # rc.d start mysqld
    # mysql_secure_installation

Außerdem dem `mysqld` in die `/etc/rc.conf` eintragen, damit er automatisch startet.

### Ruby on Rails

    # pacman -S ruby
    # pacman -S libxml2 libxslt
    # pacman -S pwgen

Um nun Ruby auszuführen, einen Benutzer `rubyuser` erstellt, für den `sudo`-Rechte eingeräumt werden müssen. (Unter Archlinux: Zur Gruppe `wheel` hinzufügen und diese via `visudo` mit `sudo`-Rechten ausstatten.)
Danach kann Rails installiert werden:

    # su rubyuser
    $ gem install rails

### Projekt vorbereiten und gems installieren

Der Projektordner `wingolfsplattform` o.ä. kann direkt im Home-Verzeichnis des neuen Benutzers angelegt werden: `/home/rubyuser/wingolfsplattform`. Hier hinein das Projekt laden, inkl. `Gemfile`. 

Die `.bashrc` von `rubyuser` muss angepasst werden:

    $ cat /home/rubyuser/.bashrc
    ...
    export RAILS_ENV='testing-aki'
    export PATH=$PATH:/home/rubyuser/.gem/ruby/1.9.1/bin

Die lokale Datenbankkonfiguration in `config/database.yml` im Abschnitt `testing-aki` auf die lokale Datenbank anpassen.

Im Projekt-Ordner können dann die gems (Pakete für Ruby) installiert werden:

    $ cd /home/rubyuser/wingolfsplattform
    $ bundle

Damit später die Assets präkompiliert werden können, wird noch eine javascript-Umgebung benötigt:

    $ gem install execjs
    $ gem install therubyracer

### Lokale Datenbank auf das Projekt vorbereiten

    $ cd /home/rubyuser/wingolfsplattform
    $ rake db:create
    $ rake db:migrate

(Oder statt `db:migrate` das entsprechende Dumping, falls dies in der Entwicklugnsumgebung vorbereitet wurde.)

Jetzt einige Skripte laufen lassen, um einige grundlegende Datenbank-Objekte zu erstellen, z.B. die Gruppe `Jeder`:

    $ rake bootstrap:all

Assetts (CSS, Javascript, etc.) vorbereiten:

    $ rake assets:precompile

### Server starten

Jetzt sollte bereits das erste (noch wenig performante) Test-System lauffähig sein.

    $ cd /home/rubyuser/wingolfsplattform
    $ rails server

### Test-Seite aufrufen

http://ruby.deiszner.de:3000/users/

HTTP-Benutzer: `aki`, Passwort: `deleted-string`

## Performance-Verbesserung mit Mongrel

    $ gem install mongrel --pre

Im Moment ist mit `ruby 1.9.3p194` die Installation der Vorab-Version von `mongrel` (`--pre`) erforderlich, da die Installation sonst fehlschlägt.

Aufruf des Servers:

    $ mongrel_rails start

Aufruf der Test-Seite:

http://ruby.deiszner.de:3000/users/

HTTP-Benutzer: `aki`, Passwort: `deleted-string`

