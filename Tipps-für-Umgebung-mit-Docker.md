# Status dieser Seite : DRAFT in Progress
***

# Ziel

Diese Seite beschreibt wie man mit einer Umgebung aus Dockercontainern erste Schritte wagen kann.

*Vorteil:*

- Der Entwickler benötigt keine lokalen Konfigurationen außer Docker, git und ggf. ssh.
- Sämtliche Abhängigkeiten zu MySQL, Ruby oder Redis sind gekapselt in Container, die lokale Arbeitsumgebung wird nicht kompromitiert. 
- Eine Dockerumgebung ist - wenn richtig aufgesetzt - näher am Produktionssystem. 
- Erste Schritte sind, wenn man mit docker vertraut ist , schnell möglich.
- Betriebssystemabhängige Tutorials können weitestgehend vermieden werden
- Längerfristig ggf. Eclipse Che nutzbar.

*Nachteil:*

- Der Entwickler muß ein Verständnis für Docker haben - imho. in Zeiten von DevOps sollt das für einen Entwickler eine Selbstverständlichkeit werden.
- tbd.

# Voraussetzungen

Erstellt wurde dieses Tutorial mit folgenden Versionen

    >docker version
    Client:
     Version:      1.11.2
     API version:  1.23

    >docker-machine version
    docker-machine version 0.7.0, build a650a40

    >docker-compose version
     docker-compose version 1.7.1, build 0a9ab35
     docker-py version: 1.8.1

In diesem Tutorial wird davon ausgegangen, dass die Docker Toolbox <https://docs.docker.com/toolbox/overview/> bekannt ist, man die die Begriffe _docker_, _virtuellen Maschine_, _docker-compose_ und _docker-machine_ voneinander abgrenzen kann, vgl. hierzu <https://docs.docker.com>. 

Linuxnutzer sollten verstehen, warum Sie keine docker-machine benötigten.

Bevor man beginnt, sollte man eine Dockerumgebung aufgesetzt habe,  Hello World Tutorials kennen.
Das Konzept des Container linkings und shares sollte vertraut sein.
<https://docs.docker.com/engine/getstarted/>

Wenn man als Host System kein aktuelles LXC OS hat, d.h. ein z.B kein Linux welches LXC unterstützt <https://help.ubuntu.com/lts/serverguide/lxc.html> , benötigt man einen Linux-Host. Für Mac und Windows ist dies aktuell docker-machine. Früher nutzte man hier boot2docker bzw. innerhalb von virtuellen Maschinen , die ggf. z.B. mit Vagrant verwaltet wurde, ein Linux System. docker-machine ist eine Tool das docker-spezfisch eine VirtualBox VM einrichtet die "Default" VM.

Sämtliche hier erläuterten Schritte , bis auf Schritt 0 natürlich,  befinden sich in beschriebener Reihenfolge kompakt auch im Makefile

# Schritt 0 : Checkout

Bevor man beginnt muß man die Wingolfsplatform natürlich auschecken

    git clone git@github.com:fiedl/wingolfsplattform.git

dann

    git checkout fs/dockerized-devenv

# Schritt 1 : docker-machine-[start|stop|restart] 

    docker-machine start default   (MAKEFILE:make dockerup)
    docker-machine stop default    (MAKEFILE:make dockerdown)
    docker-machine restart default (MAKEFILE:make dockerrestart)

[Start | Stop | restart] die bei Installation der Docker-Toolbox standardmäßig angelegten Docker Host Umgebung mit dem Namen Default.

## Bei Problemen 

Zeigt alle aktiven Docker Maschinen an

    docker-machine ls 

Damit löscht man eine Maschine !!! ggf. Datenverlust !!!

    docker-machine rm {MASCHINENNAME bzw. ID}

Damit legt man eine neue default Umgebung and

    docker-machine create --driver virtual box default

# Schritt 2: docker-setup-env 

Damit der docker Client mit dem Host (hier: default) kommunizieren kann, müssen Variablen übergeben werden.

Auslesen

    docker-machine env  

Bzw. direkt an AKTUELLE Shell übergeben:

    eval $(docker-machine env)   (MAKEFILE:dockerup)

# Schritt 3: docker-compose

Wir nutzen docker-compose (formals fig) um unsere Dockerentwicklungsumgebung zu verwalten. Hierzu studiere man die docker-compose.yml.

Im folgenden Bild werden die einzelnen *Komponenten*, deren [Funktion] und deren (Definitionsquelle), sowie ports und shares dargestellt. Eine richtige Konvention für so eine Docker Architektur ist mir leider nicht bekannt. 

    +-------------------port:3000--------------------------------------------------------------------------+
    | [application]                                                                                        |                                               
    | *web*                                                                                                |
    | (Dockerfile_web)                                                                                     |
    +-port: 3000 /box----------+...../usr/src/app.....++-----port:6379------+-port: 3306-------------------+
    | [ruby gems]              |   File Share         || [db host / cache]  | [db host / persistence]      |
    | ruby_base                |                      || redis              | db                           |
    | cacheing gems in /box    |                      || (image:redis)      | (image:library/mysql:5.6.22) |
    | Dockerfile_ruby_base)    |                      ||                    |                              |
    +--------------------------+                      ||                    |                              |
    | [volume share]           |                      ||                    |                              |
    | (box)                    |                      ||                    |                              |
    | (image:busybox)          |                      ||                    |                              |
    +--------------------------+../wingolfsplatform/..++--------------------+------------------------------+
    |  [DOCKER (Machine) PHYSICAL HOST SYSTEM]                                                             |
    |      HOST ..{your local filesystem}/wingolfsplatform/     is mounted as /usr/src/app in web          |                     
    +------------------------------------------------------------------------------------------------------+
  


## Schritt 3.1: setup (MAKEFILE:make setup)

Die einzelnen Containerimages werden wie folgt gebaut.

        docker-compose build box
        docker-compose build ruby_base
        docker-compose build web

Vom Ergebnis her:

    wingolfsplattform USER$ docker images
    REPOSITORY                    TAG                 IMAGE ID            CREATED             SIZE
    wingolfsplattform_web         latest              9adb2a566081        7 seconds ago       1.37 GB
    wingolfsplattform_ruby_base   latest              509ed71da40d        16 seconds ago      1.343 GB
    ruby                          2.3.1               7b66156f376c        7 days ago          730.8 MB

## Schritt 3.2: Initial Run (MAKEFILE:make setup)

Nach ausführen von ''make init'' haben wir folgende Images.

    wingolfsplattform USER$ docker images
    REPOSITORY                    TAG                 IMAGE ID            CREATED             SIZE
    wingolfsplattform_web         latest              9adb2a566081        4 minutes ago       1.37 GB
    wingolfsplattform_ruby_base   latest              509ed71da40d        4 minutes ago       1.343 GB
    redis                         latest              e5181bd07b8e        5 days ago          185 MB
    ruby                          2.3.1               7b66156f376c        7 days ago          730.8 MB
    mysql                         5.6.22              c8973bcead14        18 months ago       282.7 MB

Außerdem wurde die Datenbank initialisiert.

# Schritt 4: Testing

Ausführen smoke Tests (In Entwicklung / Abstimmung)
        Todo: docker-compose run web rake smoke:db
        Todo: docker-compose run web rake smoke:redis
        Todo: docker-compose run web rake smoke:mail
        Todo: docker-compose run web rake smoke:shares
        Todo: docker-compose run web rake smoke:apis:{One "ping Test" for each API Provider}
     
Ausführen aller lokalen Tests   
        docker-compose run web rake (MAKEFILE: make web_test)

# Todo: Schritt 5: Coding Cycle with Docker

## Schritt 5.1: Think 
## Schritt 5.2: Test
## Schritt 5.3: Write and Debug
## Schritt 5.4: Iterate



