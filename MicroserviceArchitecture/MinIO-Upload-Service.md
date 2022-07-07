## MinIO Upload Service (Port:`7204`)

Der MinIO Upload Service kann zum Hochladen von Dateien auf einen MinIO Object Storage über den Browser verwendet werden. 
Zu jeder Datei kann eine `JSON`-Datei mit Metadaten erstellt und ebenfalls in den Object Storage hochgeladen werden. Einige Metadaten können über die Eingabemaske eingetragen werden. Die Angabe der Metadaten basiert auf der _DIN SPEC 91391-2:2019-04_. Für DGM können noch einmal weitere Metadaten, in Anlehnung an die _DIN 18740-6_, basierend auf den Anforderungen des Projektantrages zu TerrainTwin hinzugefügt werden. 
Außerdem können Projektordner und deren Inhalt gelöscht werden.

### Funktionsweise
#### Create 

**`[GET]`** `/minioupload/createbucket/{bucket}`
- erstellt im MinIO Object Storage ein neues Bucket mit dem angegeben Namen

#### Upload (auch über HTML Interface möglich)

**`[POST]`** `/minioupload/upload`
- hochladen einer gewählten Datei in das benannte Bucket
- zusätzlich Angabe von Metadaten nach DIN SPEC 91391-2 (alle optional, aber mind. 1 Key-Value-Paar)
- und DIN 18740-6 (optional) bei DGM's
  
**`[POST]`** `/minioupload/uploadFile`
- hochladen einer gewählten Datei in das benannte Bucket

#### Delete

**`[DELETE]`** `/minioupload/deletebucket/{bucket}`
- löscht das angegebene Bucket aus dem MinIO Object Storage
- befinden sich darin noch Dateien, weren diese zuvor ebenfalls gelöscht
 

**Metadatenstruktur inklusive Angabe des Dateipfades und des Zielordners:**
```shell script
{
  "file": "string",
  "bucket": "string",
  "DIN SPEC 91391-2": {
    "type": "string",
    "description": "string",
    "creator": "string",
    "sender": "string",
    "recipients": "string",
    "suitability": "string",
    "revision": "string",
    "version": "string",
    "status": "string",
    "projectId": "string",
    "metadataSchema": "string",
    "schema": "string",
    "schemaVersion": "string",
    "schemaSubset": "string"
  },
  "DIN 18740-6": {
    "aktualitaet": "string",
    "lagereferenzsystem": "string",
    "hoehenreferenzsystem": "string",
    "projektion": "string",
    "raeumlicheAusdehnung": "string",
    "datenstruktur": "string",
    "darstellungsform": "string",
    "erfassungsmethode": "string",
    "messgenauigkeit": "string",
    "innereGenauigkeit": "string",
    "aeußereGenauigkeit": "string"
  }
}
```

### Wichtig für den Upload

Die Größe hochladbarer Dateien wird sowohl durch den Browser als auch durch den Proxy-Server standardmäßig aus Sicherheitsgründen begrenzt. Die Grenze der maximalen Uploadgröße lässt sich jedoch ändern.

1. Maximale Uploadgröße des Browsers in der Config-Datei des MinIO Upload Service festlegen:
   ```shell
spring:  
    servlet:  
        multipart:  
            max-file-size: 1000MB  
            max-request-size: 1000MB  
   ```

2. Maximale Dateigröße, die der Proxy-Server durchlässt in den Proxyeinstellungen auf dem Server unter `/etc/nginx/sites-enabled` festlegen:
  ```shell 
client_max_body_size 1000m;
```