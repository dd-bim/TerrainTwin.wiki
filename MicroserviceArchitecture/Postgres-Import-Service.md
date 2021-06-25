## Postgres Import Service (Port:`7203`)

- Angabe eines MinIO Bucket als Quellordner und einer Postgres Datenbank als Zieldatenbank, sowie eines GraphDB Repository
- bei Start des Containers Prüfung, ob Datenbank bereits über ein entsprechendes Schema und Tabellen verfügt, wennn nicht wird Schemadatei zur Erstellung dieser ausgeführt
- Tabellen im Schema:  
  - point_2d
  - point_3d
  - line_2d
  - line_3d
  - polygon_2d
  - polyfon_3d
  - solid
  - dtm_tin
  - dtm_breaklines
  - dtm_specialpoints
  - dtm_embarkment  

- Bucket wird nach Dateien mit den Endungen `.xml`, `.txt`, `.csv` durchsucht
- ist die `XML`-Datei eine LandXML-Datei werden darin TIN's gesucht und deren Points und Faces werden in ein `WKT-TIN` umgewandelt
- `TIN` wird in die Datenbank importiert
- existieren Bruchkanten, werden diese als `WKT-LINESTRING` in die Tabelle `dtm_breaklines` importiert 
- besondere Punkte werden als `WKT-POINT Z` in die Tabelle `dtm_specialpoints`importiert
- `TXT`- und `CSV`-Dateien werden nach `WKT`-Strings durchsucht und diese werden je nach Geometrietyp in die jeweilige Tabelle importiert
- für jede importierte Geometrie werden Metadaten an den GraphDB Importer gesendet, der diese in Triple umwandelt und in das als Ziel angebene Repository importiert
- HTML-Interface verfügbar
- REST-Schnittstelle kann DGM anhand einer  angegeben ID als WKT zurückgeben