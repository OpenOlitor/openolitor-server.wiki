In der Entwicklungsumgebung werden zwei Mandanten zur Verfügung gestellt. Diese sind über die Ports 9004 und 9005 erreichbar. Jeder Mandant operiert in einer eigenen MariaDB/MySQL Datenbank. Diese Datenbanken werden per docker Image zur Verfügung gestellt.

### Datenbank Docker Image starten
Das Datenbank Docker Image kann wie folgt gestartet werden:
```bash
$ cd docker/mariadb
$ docker build .
```
Ergibt als Resultat eine neue Docker ID
```bash
Step 15 : CMD /sbin/my_init -- /scripts/start.sh
 ---> Using cache
 ---> 483e9da2bb45
Successfully built 483e9da2bb45
```

Mit dieser ID kann das Docker image dann mittels Start Script zur Verfügung gestellt werden:
```bash
$ ./run.sh 483e9da2bb45

*** Running /etc/rc.local...
*** Booting runit daemon...
*** Runit started as PID 7
*** Running /scripts/start.sh...
MARIADB_USER=super
MARIADB_PASS=openolitor
MARIADB_DATA_DIR=/data
Initializing MariaDB at /data
Starting MariaDB...
151203 08:12:42 mysqld_safe Logging to syslog.
151203 08:12:42 mysqld_safe Starting mysqld daemon with databases from /data
Initializing Mandant1...
Initializing Mandant2...
```

Danach stehen die Datenbanken lokale mittels folgender JDBC URL zur Verfügung:

URL  | User | Password
------------- | -------------| -------------
[jdbc:mysql://localhost:3307/m1](jdbc:mysql://localhost:3307/m1)  | super | openolitor
[jdbc:mysql://localhost:3307/m2](jdbc:mysql://localhost:3307/m2)  | super | openolitor

### Server starten
Der Server wird über das sbt Build gestartet
```bash
openolitor-server$ sbt run
```

Die REST Schnittstellen sehen danach unter folgender Basis-URLs je nach Mandant zur Verfügung:

Mandant1:
[http://localhost:9004/](http://localhost:9004/)

Mandant2:
[http://localhost:9005/](http://localhost:9005/)