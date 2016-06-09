Zur Fehlersuche in einem System können folgende Schritte durchgeführt werden:

1. Erstellen Fix Branch basierend auf dem fehlerhaften Stream: `git branch -b fix/OO-XX prod`
1. Erstellen service-connector Verbinung zu Clouddienstleister: `cf service-connector 13000 <host>:3306`
2. Mysqldump des fehlerhaften Systems: `mysqldump -u <username> -p<password> -P 13000 -h 127.0.0.1 <dbname> > mydump.sql`
3. Importieren des Dumps in die lokale Installation: `mysql -u super -popenolitor -P 3307 -h 127.0.0.1 m1 < mydump.sql`
4. Starten des Servers im Debug Modus:```
export SBT_OPTS="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005"
sbt run
```
5. Verbinden von IDE mit Remote Debugging