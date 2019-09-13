# Tipps und Tricks für Windows 10

## Redis-Probleme
Redis kann zu Problemen führen. Daher muss es am besten im Ubuntu lokal installiert werden.

## IP-Adresse einstellen
Da Ubuntu bei Windows in einem Container ausgeführt wird, muss bei der `database.yml` die IP-Adresse des Docker-Containers eingetragen werden.
Bsp.: `192.168.99.100`