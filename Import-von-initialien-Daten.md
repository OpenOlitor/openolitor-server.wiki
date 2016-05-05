Für den Import der initialen Daten steht ein LibreOffice Spreadsheet Template zur Verfügung. 

### Testen des Imports
Die zur Verfügung gestellte Import Datei kann mittels folgendem Kommando in der Konsole getestet werden:

`sbt "run-main ch.openolitor.util.ParseImportDataApp src/main/resources/import_data_dev.ods" `

Wobei der Pfad zu der Datei entsprechend angepasst werden muss.

### Importieren einer Datei
Die Datei kann mittels curl Kommando wie folgt importiert werden:

`curl -v -F file=@src/main/resources/import_data_dev.ods -F clear=true http://localhost:9003/m1/admin/import`

Wobei mittels `clear` angegeben wird, ob die jeweiligen Datenbankstati zuerst gelöscht werden sollen oder nicht. Nach dem erfolgreichen Import werden die Messages gelöscht, damit nach einem Neustart des Systems der aktuelle Zustand nicht wieder gelöscht wird.