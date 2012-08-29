### Lokaler Rechner

    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    0m5.986s
    user    0m1.698s
    sys     0m3.985s

### Entwicklungs-Box

    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    0m16.103s
    user    0m0.867s
    sys     0m2.623s

### Test-Server ruby.deiszner.de

    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    2m52.953s
    user    1m17.712s
    sys     1m14.095s
    
### Hetzner-Server wingolfsbund.de

Hetzner MQ7: Intel® Core™ i7-920 Quad-Core, 8 GB DDR3

    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    0m3.985s
    user    0m0.176s
    sys     0m0.496s  

### Heroku wingolf.herokuapp.com 

    $ heroku run 'time for i in $(seq 1 5000); do touch /tmp/test; done'                    
    real    0m12.957s                                                                                                                     
    user    0m44.940s                                                                                                                     
    sys     0m7.140s             

### 1&1-Server wingolf.org

    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    0m5.409s
    user    0m1.024s
    sys     0m3.056s
                                                                                                         
    $ uname -a
    Linux icpu986 2.6.28.8-20120119a-iscsi-ntacker-3ware-amd-sec8-ram64-grsec #1 SMP Thu Jan 19 13:50:33 CET 2012 i686 GNU/Linux               
    
    $ ruby --version
    ruby 1.8.7 (2010-08-16 patchlevel 302) [i486-linux]
    
    $ pwgen 
    -bash: pwgen: command not found

### Neuer 1&1-Server, 8 Cores 

    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    0m14.297s
    user    0m0.504s
    sys     0m3.116s

