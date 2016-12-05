Für den Import der initialen Daten steht ein LibreOffice Spreadsheet Template zur Verfügung. 

### Testen des Imports
Die zur Verfügung gestellte Import Datei kann mittels folgendem Kommando in der Konsole getestet werden:

`sbt "run-main ch.openolitor.util.ParseImportDataApp src/main/resources/import_data_dev.ods" `

Wobei der Pfad zu der Datei entsprechend angepasst werden muss.

### Importieren einer Datei
Die Datei kann mittels curl Kommando wie folgt importiert werden:

` curl -v -F file=@src/main/resources/import_data_dev.ods --user admin@openolitor.ch:admin -F clear=true http://localhost:9003/m1/admin/import`

Wobei mittels `clear` angegeben wird, ob die jeweiligen Datenbankstati zuerst gelöscht werden sollen oder nicht. Nach dem erfolgreichen Import werden die Messages gelöscht, damit nach einem Neustart des Systems der aktuelle Zustand nicht wieder gelöscht wird.

### Manuelles vergeben von Passwörtern
Passwörter werden was BCrypt Hash in der Datenbank hinterlegt. Zum manuellen Vergeben von Passwörtern in der Import Datei oder direkt in der MySQL Konsole müssen diese per BCrypt Hash verschlüsselt werden. Dazu können im openolitor-server Projekt folgende Befehle ausgeführt werden:
```
$ sbt console
scala> import org.mindrot.jbcrypt.BCrypt
import org.mindrot.jbcrypt.BCrypt

scala> BCrypt.hashpw("<YourPassword>", BCrypt.gensalt());
res0: String = $2a$10$LEDXS0EScf24DMruAaqcV.8cS4/WKepzZTFotN/eDrL9L5UVcw0fO
```

Wobei '<YourPassword>' mit dem entsprechenden Passwort ausgetauscht werden soll. 