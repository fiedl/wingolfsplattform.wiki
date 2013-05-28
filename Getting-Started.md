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

### git installieren

```bash
# bash 
sudo apt-get install git
```

### git konfigurieren

```bash
# bash
git config --global user.name 'Your Name'
git config --global user.email 'your.email@example.com'
git config --global core.editor 'emacs' # or 'vi' or 'nano' or 'gedit' or your favorite editor.
git config --global alias.st status
git config --global alias.ci commit
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.graph 'log --oneline --decorate --graph'
git config --global alias.last 'log -1 HEAD'
git config --global color.branch auto
git config --global color.diff auto
git config --global color.interactive auto
git config --global color.status auto
```

### Github-Account

Zur Mitarbeit ist ein [Github-Account erforderlich, der hier angelegt werden kann](https://github.com/signup/free).

### Zugriff per SSH einrichten

Der Zugriff auf die Repositories erfolgt über das SSH-Protokoll. Zum einfacheren Zugriff sollte ein SSH-Key erzeugt und bei Github hinterlegt werden:

```bash
# bash
ssh-keygen -t rsa -C "your.email@example.com"
```

Der so erzeugte Schlüssel kann mit `cat .ssh/id_rsa.pub` angezeigt werden. Der so angezeigte Schlüssel muss dann auf [https://github.com/settings/ssh](https://github.com/settings/ssh) kopiert werden.

**Weitere Informationen:** [https://help.github.com/articles/generating-ssh-keys](https://help.github.com/articles/generating-ssh-keys)


### Projekt klonen

```bash
# bash
cd ~/rails
git clone git@github.com:fiedl/wingolfsplattform.git
```

Damit wird das Repository in das lokale Verzeichnis `~/rails/wingolfsplattform` kopiert.

## Hilfspakete

Desweiteren werden folgende Pakete benötigt.

```
libxml2 libxslt-dev libicu-dev imagemagick libmagick-dev libmagickwand-dev pwgen sendmail
```

Falls lokal eine MySQL-Datenbank verwendet werden soll (empfohlen), werden desweiteren die folgenden Pakete benötigt:

```
mysql-server-5.5 libmysql++-dev libmysqlclient-dev
```

Unter Ubuntu beispielsweise können diese mit `apt-get install` installiert werden.

```bash
# bash
apt-get install libxml2 libxslt-dev libicu-dev imagemagick libmagick-dev libmagickwand-dev pwgen sendmail mysql-server-5.5 libmysql++-dev libmysqlclient-dev
```

* Es muss sichergestellt werden, dass `/usr/sbin/sendmail` auf der Entwicklungsmaschine installiert ist. Der Mailer erzeugt keine Fehlermeldung. Wenn man aber keine E-Mails von der Entwicklungsmaschine erhält, findet sich vielleicht etwas im Log: `/var/log/mail.err`.

## Ruby: rbenv

Wir empfehlen die Verwendung von [rbenv](https://github.com/sstephenson/rbenv), einer Software zur Verwaltung verschiedener Ruby-Versionen auf einer Entwicklungsmaschine. Alternativ kann stattdessen beispielsweise [rvm](https://rvm.io/) oder die entsprechende Ruby-Version aus den Paketquellen des Systems verwendet werden.

Zur Installation von rbenv ist wie folgt vorzugehen:

1. Gegebenenfalles Ruby über die systemeigene Paketverwaltung deinstallieren.
1. Gegebenenfalles [rvm entfernen](http://stackoverflow.com/questions/3558656/how-to-remove-rvm-ruby-version-manager-from-my-system).
1. [rbenv installieren](https://github.com/sstephenson/rbenv/#installation). Hierbei aber darauf achten, dass die Initialisierung in 
`~/.bashrc` erfolgt, nicht in `.profile`, sofern die Systemarchitektur das so vorsieht (z.B. bei Ubuntu).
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
