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
    
