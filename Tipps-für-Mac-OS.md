### Empfohlene Applikationen

* Terminal: [iTerm2](http://www.iterm2.com/)
* Editor: [Text Mate 2](https://api.textmate.org/downloads/release)

### Hilfspakete installieren

* Ruby ist in Version 1.8.7 bereits vom System mitgeliefert.
* [XCode](https://developer.apple.com/xcode/) installieren.
* In XCode die "Command Line Tools" installieren (unter "Einstellungen", "Downloads").
* [Homebrew](https://www.ruby-lang.org/de/) installieren:
    ```bash
    ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"
    ```
* Mit Hilfe von `brew doctor` alle bestehenden Probleme beheben.
* Git installieren: `brew install git`. Außerdem ist der [Github-Gui-Client für Mac OS](https://central.github.com/mac/latest) recht gut.
* Git Completion: `brew install bash-completion`. Dann den Anweisungen folgen, um sie einzubinden.
* Hilfspakete für die Plattform: `brew install libxml2 icu4c imagemagick pwgen ghostscript` 
* MySQL: 
    ```bash
    brew install mysql
    ln -sfv /usr/local/opt/mysql/*.plist ~/Library/LaunchAgents
    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mysql.plist
    mysql_secure_installation
    ```
* PhantomJS: `brew install phantomjs`

Dann kann im [Getting-Started-Guide mit der Konfiguration von Git](https://github.com/fiedl/wingolfsplattform/wiki/Getting-Started#git-konfigurieren) fortgefahren werden.

### Trouble Shotting

#### Kann `rmagick` nicht installieren.

Wenn das gem `rmagick` bei der Installation einen Fehler meldet, schafft [dieser Trick](http://stackoverflow.com/a/15180272/2066546) Abhilfe:

```bash
brew remove imagemagick
brew install imagemagick --disable-openmp --build-from-source
```

#### CarrierWave-Rmagick-Fehler beim Ausführen der Tests

**Fehler:** CarrierWave::ProcessingError: Failed to manipulate with rmagick, maybe it is not an image? Original Error: Postscript delegate failed 

**Lösung:** Wahrscheinlich [fehlt schlicht ghostscript](https://github.com/carrierwaveuploader/carrierwave/pull/577): `brew install ghostscript`.