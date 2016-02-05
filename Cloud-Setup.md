# Cloud-Foundry
Das Projekt ist für das Deployment in eine [Cloud Foundry](https://www.cloudfoundry.org/) (CF) Umgebung vorbereitet. Die Konfiguration bezieht sich auf die [CF Umgebung der Swisscom](https://developer.swisscom.com).

Alle notwendigen Konfigurationen finden sich in der Datei [manifest.yml](https://github.com/OpenOlitor/openolitor-server/blob/master/manifest.yml). Es handelt sich um:
* host*
* domain*
* name*
* memory
* # instanzen
* Pfad der zu installierenden Datei
* Buildpack (damit die Scala-App im Java-Container ausgeführt wird)
* Umgebungsvariablen:
  * JBP_CONFIG_OPEN_JDK_JRE: gibt die Java-Version an (aktuell 1.7)
  * config.resource in JAVA_OPTS: gibt die zu verwendende Konfigurationsdatei an

(*) müssen beim Deployment auf andere CF-Umgebungen geändert werden

Folgende Schritte müssen durchgeführt werden, um ein Deployment von der Konsole aus durchzuführen:
* Installation von Scala etc. -> [Entwicklungs Setup](https://github.com/OpenOlitor/openolitor-server/wiki/Entwicklungs-Setup)
* Installation der [Cloud Foundry CLI](https://github.com/cloudfoundry/cli#downloads)
* Applikation auf der Konsole builden: `sbt clean compile`
* Applikation in CF pushen: `cf push`
* Fertig :)


In Zukunft können hier Anleitungen weiterer Cloud-Plattformen hinzu kommen.