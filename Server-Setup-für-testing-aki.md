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
    # uname -a
    Linux myhost 3.0-ARCH #1 SMP PREEMPT Wed Aug 17 20:24:07 UTC 2011 i686 GNU/Linux

## Zugang

    $ ssh root@ruby.deiszner.de
    # su rubyuser

Das Passwort ist bei Deißner oder Fiedlschuster zu erfragen.

## System-Update vor dem Setup 

    # pacman -Syyu
    # pacman -S filesystem --force
    # mv /etc/profile.d/locale.sh /root/etc-profile-d-locale-sh-deak
    # pacman -Su

## Ruby on Rails

    # pacman -S ruby
    # pacman -S libxml2 libxslt

Um nun Ruby auszuführen, einen Benutzer `rubyuser` erstellt, für den `sudo`-Rechte eingeräumt werden müssen. (Unter Archlinux: Zur Gruppe `wheel` hinzufügen und diese via `visudo` mit `sudo`-Rechten ausstatten.)
Danach kann Rails installiert werden:

    # su rubyuser
    $ gem install rails

## gems des Projektes installieren

Der Projektordner `wingolfsplattform` o.ä. kann direkt im Home-Verzeichnis des neuen Benutzers angelegt werden: `/home/rubyuser/wingolfsplattform`.

In diesem Ordner können dann die gems (Pakete für Ruby) installiert werden:

    $ cd /home/rubyuser/wingolfsplattform
    $ bundle

