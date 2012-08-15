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
                                                                                                         
                   