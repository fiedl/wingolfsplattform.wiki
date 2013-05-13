## Einführende Literatur
### Git
- http://try.github.com/
- http://gitreal.codeschool.com/
- https://help.github.com/articles/set-up-git
- http://git-scm.com/book/ch1-3.html

### Ruby on Rails
- http://railscasts.com/episodes/310-getting-started-with-rails
- http://ruby.railstutorial.org/ruby-on-rails-tutorial-book
- http://guides.rubyonrails.org/getting_started.html

## Versionskontrolle mit Git

- git installieren
- github-Account

## Ruby: rbenv

1. Gegebenenfalles Ruby über die systemeigene Paketverwaltung deinstallieren.
1. Gegebenenfalles [rvm entfernen](http://stackoverflow.com/questions/3558656/how-to-remove-rvm-ruby-version-manager-from-my-system).
1. [rbenv installieren](https://github.com/sstephenson/rbenv/#installation). Hierbei aber darauf achten, dass die Initialisierung in 
`~/.bashrc` erfolgt, nicht in `.profile`, sofern die Systemarchitektur das so vorsieht.
1. Gegebenenfalles globale Ruby-Version setzen. Die Ruby-Version wird lokal durch die Datei `.ruby-version` im Repository festgelegt. Sollte man jedoch auch an anderen Ruby-Programmen arbeiten, empfiehlt sich das Setzen einer globalen Version: `$ rbenv global 1.9.3-
p327`.
 1. Die virtuellen Ruby-Binaries der Pfad-Variable hinzufügen: `$ echo 'export PATH="$HOME/.rbenv/shims:$PATH"' >> ~/.profile`
 1. Die Shell reinitialisieren: `$ exec $SHELL -l`
 1. Überprüfen, ob alles funktioniert. Das folgende Kommando sollte die aktuelle Ruby-Version anzeigen: `$ ruby --version`
 
 #### Installation der aktuellen Ruby-Version
 
 Sollte beim Ausführen von Ruby im Projektverzeichnis ein Fehler auftreten, der besagt, dass die benötigte Ruby-Version nicht installiert ist (z.B. `rbenv: version `2.0.0-p0' is not installed`), kann diese Version einfach nachinstalliert werden:
 
 ```bash
 $ rbenv install 2.0.0-p0  # im Allgemeinen
 $ rbenv install 2.0.0-p0 CONFIGURE_OPTS="--with-readline-dir=/usr/include/readline"  # Ubuntu 12.04 LTS
 $ rbenv rehash
 ```
 
 Möglicherweise wird danach eine neue Installation des Gem Bundlers erforderlich: `$ gem install bundle && rbenv rehash`
 
 * Danach die Shell neustarten (`$ bash -l`) und die Gems installieren: `$ bundle install`.
 * Das Systempaket `libruby1.9.1` oder neuer installieren.
 
 * `gem install rb-readline`, damit `guard` funktioniert (für die korrekte Ruby-Version).  (TODO: Ist dies noch nötig?)


## Dependencies

* Es muss sichergestellt werden, dass `/usr/sbin/sendmail` auf der Entwicklungsmaschine installiert ist. Der Mailer erzeugt keine Fehlermeldung. Wenn man aber keine E-Mails von der Entwicklungsmaschine erhält, findet sich vielleicht etwas im Log: `/var/log/mail.err`.

## Projekt klonen

```bash
cd ~/rails
git clone git@github.com:fiedl/wingolfsplattform.git
cd ~/rails/wingolfsplattform
bundle install
bundle exec rake db:create db:migrate
bundle exec rake bootstrap:all
bundle exec rake db:test:prepare
bundle exec rake
```

## Datenbank und Konfiguration
## Tests laufen lassen
