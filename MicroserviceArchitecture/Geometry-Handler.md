## Geometry Handler (Port:`7203`)

Der Geometry Handler verwaltet den Import und Export aller Geometrien in und aus einer Postgres-Datenbank. Die Export API ist in Anlehnung an die [OGC API Specification](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html) gestaltet und bietet Abfragemöglichkeiten auf verschiedenen Ebenen. Importiert werden `WKT`-Geometrien, welche aus verschienene Dateien gelesen bzw. erstellt werden (`XML`/`LandXML`, `TXT`/`CSV`). Während des Imports werden Informationen, wie die UUID, die räumliche und geometrische Dimension und der Pfad zur Quelldatei gesammelt und an den [File Input Handler](./Discovery-Eureka-Server) gesendet. Dieser erstellt daraus in der GraphDB-Datenbank eine Instanz der Geometrie, welche weiter semantisch angereichert und verlinkt werden kann. Jede Instanz erhält einen eindeutigen Link, über den sich die Geometrie in der Postgres-Datenbank zweifelsfrei über die REST-Schnittstelle abfragen lässt. 

### Funktionsweise
#### Import:  

**`[GET]`** `/geometry/import/bucket/{bucket}/graphDbRepo/{graphDbRepo}`

- Angabe eines MinIO Bucket als Quellordner und einer Postgres Datenbank als Zieldatenbank, sowie eines GraphDB Repository
- bei Start des Containers Prüfung, ob Datenbank bereits über ein entsprechendes Schema und Tabellen verfügt, wennn nicht wird Schemadatei zur Erstellung dieser ausgeführt
- Tabellen im Schema:  
  - point_2d
  - point_3d
  - line_2d
  - line_3d
  - polygon_2d
  - polygon_3d
  - solid
  - dtm_tin
  - dtm_breaklines
  - dtm_specialpoints
  - dtm_embarkment  

- Bucket wird nach Dateien mit den Endungen `.xml`, `.txt`, `.csv` durchsucht
- ist die `XML`-Datei eine LandXML-Datei, werden darin TIN's gesucht und deren Points und Faces werden in ein `WKT-TIN` umgewandelt
- `TIN` wird in die Datenbank importiert
- existieren Bruchkanten, werden diese als `WKT-LINESTRING` in die Tabelle `dtm_breaklines` importiert 
- besondere Punkte werden als `WKT-POINT Z` in die Tabelle `dtm_specialpoints`importiert
- `TXT`- und `CSV`-Dateien werden nach `WKT`-Strings durchsucht und diese werden je nach Geometrietyp in die jeweilige Tabelle importiert
- für jede importierte Geometrie werden Metadaten an den [File Input Handler](./Discovery-Eureka-Server) gesendet, der diese in Triple umwandelt und in das als Ziel angebene Repository importiert

**`[GET]`** `/geometry/import/bucket/{bucket}/graphDbRepo/{graphDbRepo}/file/{filename}`
- zusätzlich zum Vorherigen Angabe eines Dateinamens, sodass nur eine spezielle Datei importiert wird

#### Export:  

**`[GET]`** `/geometry/export/` 
- Landing Page, auf der u.a. Verlinkungen auf die Unterseiten verseisen (noch nicht implementiert) 
    
**`[GET]`** `/geometry/export/conformance` 
- gibt Konformitätsklassen aus Standards und Spezifikationen an (noch nicht implementiert, eventuell nicht benötigt)  

**`[GET]`** `/geometry/export/collections`  
- gibt die Namen aller Geometrie-Tabellen zurück

**`[GET]`** `/geometry/export/collections/{collectionId}` 
- gibt Informatione über eine Tabelle zurück

**`[GET]`** `/geometry/export/collections/{collectionId}/items`  
- gibt die ID's aller Elemente einer Tabelle zurück
  
**`[GET]`** `/geometry/export/collections/{collectionId}/items/{featureId}` 
- gibt die Geometrie des Elementes mit der angegeben ID im Koordinatenreferenzsystem ETRS89 / UTM Zone 32N zurück
   
**`[GET]`** `/geometry/export/collections/{collectionId}/items/{featureId}/epsg/{epsg}`
- gibt die Geometrie des Elementes mit der angegeben ID im gewünschten Koordinatenreferenzsystem zurück  
  
    
Alle Abfragen werden als SQL-Befehl an die Datenbank gesendet.