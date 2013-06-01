## 1. Benötigte Pakete
   Für Gentoo braucht man folgende Pakete:

```
#bash
emerge git openssl libxml2 libxslt dev-libs/icu \=media-gfx/imagemagick-6.8.5.4 \=dev-ruby/rmagick-2.13.2 pwgen sendmail magickwand dev-ruby/mysql2
```

## 2. Troubleshooting
### 2.1 Das Paket `magickwand`
Für `magickwand` braucht man das Paket `imagemagick` in einer Version >= 6.8.2. Mit dem oben abgedruckten Kommando wird automatisch eine höhere Version installiert.

### 2.2. Das Paket `rmagick`
Von `rmagick` braucht man die Version 2.13.2. Genauso wie bei `magickwand`, wird dieses Paket in der Version 2.13.2 mit dem oben abgedruckten Kommando installiert.

Hat man `imagemagick` mit der folgenden USE-Flag-Kombination installiert, funktioniert die Installation von `rmagick` nicht.

```
media-gfx/imagemagick X bzip2 cxx jpeg lcms openmp pango png svg tiff truetype xml zlib -autotrace corefonts djvu fftw fontconfig fpx graphviz -hdri jbig jpeg2k lqr lzma opencl openexr perl -postscript q32 q64 q8 -raw -static-libs webp wmf
```

### 2.3. `gem install bundle` schlägt mit Fehlermeldung `... no such file to load — auto_gem ...` fehl
Um diesen Fehler zu beheben, legt man sich in seiner Shell-RC folgenden alias an:
```
alias wp="cd /path/to/wingolfsplattform && export RUBYOPT=''"
```

### 2.4. MySQL-Datenbanken noch nicht initialisiert
Da Gentoo die MySQL-Datenbank nach der Installation nicht initialisiert, muss das von Hand gemacht werden.
```
/usr/bin/mysql_install_db
```
