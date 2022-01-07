## BIMserver Query Service (Port:`7208`)

Mit dem BIMserver Query Service können Abfragen an die API des BIMservers gestellt werden. Unter anderem lassen sich damit Projekte anlegen, IFC Dateien hochladen und künftig auch Teile eines Modells abfragen.

### Funktionsweise

**`[GET]`** `/querybimserver/create`
- Anlegen eines neuen Projektes durch Angabe eines Namens und der IFC Version (`IFC2X3TC1` oder `IFC4`)

**`[GET]`** `/querybimserver/checkin`
- Hochladen einer IFC Datei in ein Projekt durch Angabe der Projekt ID (`poid`) 
- *(Aktuell ist die IFC Datei noch hardkodiert festgelegt)*

**`[GET]`** `/querybimserver/createAndCheckin`
- Anlegen eines neuen Projektes und Upload einer IFC Datei in dieses 
- *(Aktuell ist die IFC Datei noch hardkodiert festgelegt)*

**`[GET]`** `/querybimserver/getAllProjects`
- Abfrage aller exisitierenden Projekte, um z.B. die Projekt ID (`poid`) herauszufinden

**`[GET]`** `/querybimserver/getRevisionId`
- gibt die aktuelle Revisions ID (`roid`) für ein Projekt aus, Angabe der Projekt ID (`poid`) 
- *(Aktuell ist die poid noch hardkodiert festgelegt)*

**`[GET]`** `/querybimserver/getWalls`
- Abfrage aller Wände eines Modells, dafür Angabe von Projekt ID (`poid`) und Revisions ID (`roid`) 
- *(Aktuell sind poid und roid noch hardkodiert festgelegt)*