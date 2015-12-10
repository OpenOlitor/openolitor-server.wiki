Folgende Schritte müssen bei der Einführung von neuen Entitäten durchgeführt werden

### Darstellen der Listeneinträge
1. Definition des Listenmodels
2. Erstellen Route
3. Erstellen SQL Abfrage
4. BaseEntitySQLSyntaxSupport für die neue Entität
4.1 Erstellen TypeBinder für Abfrage (und alle abhängigen Case classes/objects)
4.2 Erstellen ParameterBinder für Abfrage (und alle abhängigen Case classes/objects)
5. Erstellen Json Format zum Ausliefern des Resultates  (und alle abhängigen Case classes/objects)
6. Erstellen Tabellen-Create und Drop Script bei der DB initialisierung

### Erstellen eines neuen Eintrags
1. Definition Create Model
2. Erstellen Route mit entity(as[])
3. Definition Json Format für as Einlesen der Entität
4. Handling des EntityInsertEvent im modulspezifischen InsertService

### Abfragen eines Detaileintrages
Falls ein anderes Detail-Objekt erforderlich ist, als das Tabellenobjekt:

1. Definition des Detail-Objektes
2. Definition des Json Format des DetailObjektes

Danach:

1. Erstellen Route
3. Erstellen SQL Abfrage mit Mapping auf das Detailobjekt

### Updaten einer Entität
1. Definition eines Update Objektes (ohne id)
2. Erstellen Route
3. Definition Json Format für as Einlesen der Entität
4. Handling der EntityUpdatedEvent im modulspezifischen UpdateService
5. Überschreiben der updateParameters im BaseEntitySQLSyntaxSupport der Entität

### Löschen einer Entität
1. Erstellen Route
2. Handling des EntityDeletedEvent im modulspezifischen DeleteService