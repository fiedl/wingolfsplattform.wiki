=== Lokaler Rechner ===
    $ time for i in $(seq 1 5000); do touch /tmp/test; done
    real    0m5.986s
    user    0m1.698s
    sys     0m3.985s

=== Entwicklungs-Box ===
