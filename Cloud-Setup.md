# Cloud-Foundry
Das Projekt ist für das Deployment in eine [Cloud Foundry](https://www.cloudfoundry.org/) (CF) Umgeung forbereitet. Die Konfiguration bezieht sich auf die [CF Umgebung der Swisscom](https://developer.swisscom.com).

Alle notwendigen Konfigurationen finden sich in der Datei [manifest.yml](https://github.com/OpenOlitor/openolitor-server/blob/master/manifest.yml). Es handelt sich um:
* host*
* domain*
* name*
* memory
* # instanzen
* Pfad der zu installierenden Datei
* Buildpack (damit die Scala-App korrekt erstellt wird)

* müssen beim Deployment auf andere Umgebungen geändert werden

Folgende Schritte müssen durchgeführt werden, um ein Deployment von der Konsole aus durchzuführen:
* Installation von Scala etc. -> [Entwicklungs Setup](https://github.com/OpenOlitor/openolitor-server/wiki/Entwicklungs-Setup)
* Installation der [Cloud Foundry CLI](https://github.com/cloudfoundry/cli#downloads)
* Applikation auf der Konsole builden: `sbt clean compile`
* Applikation in CF pushen: `cf push`
* Fertig :)


In Zukuft können hier Anleitungen weiterer Cloud-Plattformen hinzu kommen.