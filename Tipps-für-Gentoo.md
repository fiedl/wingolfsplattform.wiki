Das hier ist erst einmal ein halbwegs geordneter Braindump.
## 0.1. Eigenheiten von Gentoo
Dieser Punkt ist für alle, die keine oder nur sehr wenig Erfahrung mit Gentoo haben, gedacht.
Gentoo ist in vielerlei Hinsicht etwas eigen. Man muss alles selbst kompilieren, bekommt dafür aber ein System, das zu einem passt. Daher gibt es für Gentoo auch keine $NAME-dev Pakete so wie unter Ubuntu oder Debian.

## 0.2. USE-Flags und andere Gemeinheiten
Bei den zu installierenden (Hilfs-)Paketen ist es erst einmal am besten, wenn ihr die USE-Flags einfach so lasst, wie sie sind. Damit fahrt ihr anfangs recht gut. Sollte man für ein Paket bestimmte USE-Flags brauchen erwähne ich das unten bei "Troubleshooting".

## 0.3 Welche Schritte des [Getting-Started-Guides](https://github.com/fiedl/wingolfsplattform/wiki/Getting-Started) brauche ich überhaupt?

Schritt 1 lohnt sich immer.

Schritt 2 ab 'git konfigurieren'

Schritt 3 gar nicht - das wird alles hier abgearbeitet

Schritt 4 kann man so wie er ist übernehmen

Schritt 5 ab Konfiguration von MySQL

und ab da alles weitere.


# 1. Benötigte Pakete
   Für Gentoo braucht man die gleichen Pakete, wie für Ubuntu auch, allerdings heißen sie bei Gentoo etwas anders. Hier als ein Befehl für die Kommandozeile:

```
#bash
emerge git openssl libxml2 libxslt dev-libs/icu \=media-gfx/imagemagick-6.8.5.4 \=dev-ruby/rmagick-2.13.2 pwgen sendmail magickwand dev-ruby/mysql2
```

# 2. Troubleshooting
Bei der Installation der Pakete bin ich über einige Steinhaufen gestolpert und habe mir überlegt, wen ich damit bewerfen kann. Damit euch das nicht passiert, hier einige Lösungswege.

### 2.1 Das Paket `magickwand`
Für `magickwand` braucht man php-5.3. Das wird aber automatisch als Abhängigkeit mit reingezogen. Da braucht ihr also nichts ändern. Was ihr aber auf jeden Fall tun solltet ist in eurer `/etc/portage/package.use` eine Zeile `=dev-lang/php-5.3.23::gentoo gd` einfügen. Bei mir hat das nur so gebaut. Weiterhin braucht man für `magickwand` das Paket `imagemagick` in einer Version >= 6.8.2. Mit dem oben abgedruckten Kommando wird automatisch eine höhere Version installiert und das Problem besteht nicht.

### 2.2. Das Paket `rmagick`
Damit ihr im Plattformprojekt mitarbeiten könnt, braucht ihr die Version 2.13.2 von `rmagick`. Genauso wie bei `magickwand`, wird dieses Paket in der Version 2.13.2 mit dem oben abgedruckten Kommando installiert.

Bei `rmagick` wird ein Bug getriggert, wenn man `imagemagick` mit folgender USE-Flag-Kombination installiert. HINWEIS: Diese Zeile NICHT kopieren!
```
media-gfx/imagemagick X bzip2 cxx jpeg lcms openmp pango png svg tiff truetype xml zlib -autotrace corefonts djvu fftw fontconfig fpx graphviz -hdri jbig jpeg2k lqr lzma opencl openexr perl -postscript q32 q64 q8 -raw -static-libs webp wmf
```
Einen entsprechenden Bugreport werde ich noch aufsetzen.

### 2.3. `gem install bundle` schlägt mit Fehlermeldung `... no such file to load — auto_gem ...` fehl
Einfach einen alias anlegen mit (so oder so ähnlich)
```
alias wp="cd /path/to/wingolfsplattform && export RUBYOPT=''"
```
in eure Shell-RC eintragen und neu laden. Das hat das Problem bei mir behoben.

### 2.4. MySQL-Datenbanken noch nicht initialisiert
Da Gentoo die MySQL-Datenbank noch nicht initialisiert nach der Installation muss das von Hand gemacht werden.
```
/usr/bin/mysql_install_db
```

# 3. Disclaimer
Da ich davon ausgehe, dass zumindest die Dokumentationen zu [portage](http://www.gentoo.org/doc/en/handbook/handbook-x86.xml?part=2&chap=1) und den [USE-Flags](http://www.gentoo.org/doc/en/handbook/handbook-x86.xml?part=2&chap=2) gelesen wurden, gehe ich auf Fragen wie "Was mach ich jetzt, wenn portage mault?" nicht ein.