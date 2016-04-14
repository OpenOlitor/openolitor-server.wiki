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

## Zugang zur Datenbank auf CloudFoundry
Die Datenbank innerhalb der CloudFoundry Infrastruktur ist nicht direkt zugänglich. Das CF-CLI ermöglicht es aber sehr einfach einen Tunnel zu öffnen. Dazu wird das Swisscom [service-connector-Plugin](http://docs.developer.swisscom.com/service-connector/) benötigt.
Nach der Installation funktioniert das Öffnen eines Ports wie folgt:
`cf service-connector 13000 10.0.20.100:3306`

## Zugang per SSH
Der Zugang zu den CF-Instanzen per ssh ist nun möglich. Damit dies gelingt, müssen folgende Schritte durchgeführt werden:
* CF App stoppen (per Web oder CLI)
* (Einmalig) Diego-Enabler installieren: `cf install-plugin Diego-Enabler -r CF-Community`
* `cf enable-diego [application_name]`
* `cf enable-ssh [application_name]`
* `cf ssh [application_name]`

Teilweise auch in der [Dokumentation der Swisscom](https://docs.developer.swisscom.com/devguide/deploy-apps/ssh-apps.html#ssh-command) beschrieben.

# Weitere Cloud-Plattformen
In Zukunft können hier Anleitungen weiterer Cloud-Plattformen hinzu kommen.
Falls Sie OpenOlitor auf einer anderen Plattform betreiben, dann tragen Sie bitte zur Dokumentation bei. Danke!