## Literatur 

* Pragmatic Programmer Bookshelf: Deploying Rails, 2012

## Vagrant

* Installieren der aktuellen Ruby-Version auf dem Host: [[http://www.ruby-lang.org/de/downloads/]]
* Installieren von Vagrant auf dem Host: [[http://downloads.vagrantup.com/]]

## Setup des virtuellen Servers 

Virtuellen Server mit Vagrant erstellen:

    $ vagrant box add arch64 http://ftp.heanet.ie/mirrors/sourceforge/v/project/va/vagrantarchlinx/2011.08.19/archlinux_2011.08.19.box
    $ cd ~/vagrant
    $ mkdir server-testing-aki; cd server-testing-aki
    $ vagrant init

Konfiguration der virtuellen Maschine: `~/vagrant/server-testing-aki/Vagrantfile`

    config.vm.define :server_testing_aki_app do |server_testing_aki_app_config|
      server_testing_aki_app_config.vm.customize ["modifyvm", :id, "--name", "app", "--memory", "512"]
      server_testing_aki_app_config.vm.box = "arch64"
      server_testing_aki_app_config.vm.forward_port 22, 2222, :auto => true
      server_testing_aki_app_config.vm.share_folder "puppet", "/etc/puppet", "../wingolfsplattform_ops"
    end

Die virtuelle Maschine starten und einloggen:

    $ vagrant up
    $ vagrant ssh

## Schnitstelle zu Puppet

    server-testing-aki-app# useradd --comment "Puppet" --no-create-home --system --shell /bin/false puppet
    server-testing-aki-app# gem install puppet -v 2.7.12 --no-rdoc --no-ri

