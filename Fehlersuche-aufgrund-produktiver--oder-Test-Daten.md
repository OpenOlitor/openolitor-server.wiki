Zur Fehlersuche in einem System können folgende Schritte durchgeführt werden:

**Erstellen Fix Branch basierend auf dem fehlerhaften Stream**
```
git branch -b fix/OO-XX prod
```
**Erstellen service-connector Verbinung zu Clouddienstleister** 
```
cf service-connector 13000 <host>:3306
```
**Mysqldump des fehlerhaften Systems**
```
mysqldump -u <username> -p<password> -P 13000 -h 127.0.0.1 <dbname> > mydump.sql
```
**Importieren des Dumps in die lokale Installation**
```
mysql -u super -popenolitor -P 3307 -h 127.0.0.1 m1 < mydump.sql
```
**Starten des Servers im Debug Modus**
```
export SBT_OPTS="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005"
sbt run
```
**Verbinden von IDE mit Remote Debugging**