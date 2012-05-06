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

## Zugang

    $ ssh root@ruby.deiszner.de
    # su rubyuser

Das Passwort ist bei Deißner oder Fiedlschuster zu erfragen.

## Ruby-Setup 

### Vorbereitung (Deißner)

Ruby- und RVM-Setup nach diesem Tutorial:
http://www.asconix.com/howtos/debian/ruby-rails-rvm-debian-howto

### openssl

`bundle install` löst einen Fehler aus. Gleicher Fehler wird ausgelöst, wenn man in einem Ruby-Skript `require "openssl"` verwendet.

Zunächst muss openssl installiert werden und dann ruby. Siehe:
http://stackoverflow.com/questions/9021208/rvm-ruby-on-rails-issue-openssl,
https://rvm.io/packages/openssl/

    # aptitude install openssl
    # which openssl
    /usr/bin/openssl
    # rvm reinstall 1.9.3 --with-openssl-dir=/usr/bin


.

Broadcast message from root@server4.deiszner.de (Sun May  6 05:55:01 2012):
Power button pressed 
The system is going down for system halt NOW!
Connection to ruby.deiszner.de closed by remote host.
Connection to ruby.deiszner.de closed.
