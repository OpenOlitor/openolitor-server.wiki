Berichtsvorlagen und die ReportEngine selber können mit Hilfe einer kleine Scala App verifiziert werden.
Dazu kann das folgende sbt Kommando in der Kommandozeile ausgeführt werden:

```
sbt "run-main ch.openolitor.util.ReportDocumentProcessorApp <berichtsvorlage> <json-daten> <ausgabedatei>"
```

Wird die Ausgabedatei nicht gesetzt, wird das Resultat in eine temporäre Datei geschrieben.
z.B.:

```
sbt "run-main ch.openolitor.util.ReportDocumentProcessorApp src/main/resources/reporting/SimpleReportTemplate.odt src/main/resources/reporting/SimpleReportData.json"
```

Resultat:
```
...
Save result document...
Report successful processed. Output file: /tmp/report5404297817167771625.odt
[success] Total time: 90 s, completed May 26, 2016 6:59:28 AM
```


