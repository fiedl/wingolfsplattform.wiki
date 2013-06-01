## 1. Benötigte Pakete
   Für Gentoo braucht man folgende Pakete:

```
#bash
emerge git openssl libxml2 libxslt dev-libs/icu \=media-gfx/imagemagick-6.8.5.4 \=dev-ruby/rmagick-2.13.2 pwgen sendmail magickwand dev-ruby/mysql2
```

## 2. Troubleshooting
Bei der Installation der Pakete bin ich über einige Sachen gestolpert.

### 2.1 Das Paket `magickwand`
Für `magickwand` braucht man das Paket `imagemagick` in einer Version >= 6.8.2. Mit dem oben abgedruckten Kommando wird automatisch eine höhere Version installiert.

### 2.2. Das Paket `rmagick`
Damit ihr im Plattformprojekt mitarbeiten könnt, braucht ihr die Version 2.13.2 von `rmagick`. Genauso wie bei `magickwand`, wird dieses Paket in der Version 2.13.2 mit dem oben abgedruckten Kommando installiert.

### 2.3. `gem install bundle` schlägt mit Fehlermeldung `... no such file to load — auto_gem ...` fehl
Einfach einen alias anlegen mit (so oder so ähnlich)
```
alias wp="cd /path/to/wingolfsplattform && export RUBYOPT=''"
```
in eure Shell-RC eintragen und neu laden. Das hat das Problem bei mir behoben.

### 2.4. MySQL-Datenbanken noch nicht initialisiert
Da Gentoo die MySQL-Datenbank nach der Installation nicht initialisiert, muss das von Hand gemacht werden.
```
/usr/bin/mysql_install_db
```