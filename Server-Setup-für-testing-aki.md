# Server-Setup für testing-aki

Um auch denjenigen Mitgliedern des AK Internet, die keine lokale Entwicklungsumgebung aufgesetzt haben, die Möglichkeit zu geben, die Plattform zu testen, wurde ein entsprechender Test-Server aufgesetzt. 

Dieser Artikel dokumentiert den Vorgang, damit die Erfahrungen für den Setup des Produktionsservers verwendet werden können. 

# Test-Umgebung

Die Test-Plattform ist zu erreichen unter:
http://ruby.deiszner.de

Diese Umgebung stellt den Stand des Branches [testing-aki](https://github.com/fiedl/wingolfsplattform/tree/testing-aki)
dar.

# Setup-Protokoll

## Maschine und Betriebssystem
    # lsb_release -a
    Distributor ID: Debian
    Description:    Debian GNU/Linux 6.0.4 (squeeze)
    Release:        6.0.4
    Codename:       squeeze

    # uname -mrs
    Linux 2.6.32-5-amd64 x86_64

Das Host-System führt täglich um 5:55 Uhr eine Datensicherung durch, weswegen der Testserver zu dieser Zeit für einige Minuten heruntergefahren wird.

## Zugang

    $ ssh root@ruby.deiszner.de
    # su rubyuser

Das Passwort ist bei Deißner oder Fiedlschuster zu erfragen.

## Ruby-Setup 

### Vorbereitung (Deißner)

Ruby- und RVM-Setup nach diesem Tutorial:
http://www.asconix.com/howtos/debian/ruby-rails-rvm-debian-howto

### Installation von RVM

Nachdem mit diesem Setup verschiedene Fehler auftraten, insbesondere +rails+ und +bundle+ nicht funktionierten, ein neuer Versuch:

http://www.ruby-auf-schienen.de/buch/rails3-install-debian.html
