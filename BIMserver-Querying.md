# BIMserver - Abfrage von Ifc-Teilmodellen und Properties über API und BIMvie.ws als JSON-Query 

## Hilfreiche Informationsquellen

Wiki-Seite zu JSON Queries (Beispiele sind nicht alle aktuell!)   
https://github.com/opensourceBIM/BIMserver/wiki/JSON-Queries 

Wiki zum Download von Ifc Dateien aus Abfragen über die API  
https://github.com/opensourceBIM/BIMserver/wiki/Downloading-models  

verwendbare Ifc Versionen  
https://standards.buildingsmart.org/IFC/RELEASE/IFC2x3/TC1/HTML/
https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2/HTML/

Add propertyset name to property query  
https://github.com/opensourceBIM/BIMserver/issues/678

Query stdlib inverse relationships  
https://github.com/opensourceBIM/BIMserver/issues/1081

Filtering an "include" by using outputTypes and properties  
https://github.com/opensourceBIM/BIMserver/issues/1135

Get properties of objects  
https://github.com/opensourceBIM/BIMserver/issues/1069

Load IfcProduct with properties by specific property set name or property name  
https://github.com/opensourceBIM/BIMserver/issues/1041


## Bibliotheken für Teilabfragen
https://github.com/opensourceBIM/BIMserver/tree/master/BimServer/src/org/bimserver/database/queries/json


## Allgemeines

- Abfragen sind so angelegt, das man mit jeder Zeile bzw. Ebene neue Informationen hinzufügt (statt Informationen auszuschließen)
- einige JSON-Keys sind als Einzahl und Mehrzahl verfügbar, um ggf. ein Array mit einer Liste von Elementen aufzunehmen (z.B: `type`/`types`, `include`/`includes`, ...)
- Bisher 
- In manchen Abfragen taucht `doubleBuffer` auf, dies ist mittlerweile per default auf `true` gesetzt, kann daher ignoriert werden 
  
  <em>"So basically what the doublebuffer argument does is:
    - Execute the query a first time, not sending the results to the serializer, and only keeping track of the Object IDs of the objects that are resolved
    - Execute the query a second time, this time it already known which IDs are going to be sent, so everything should be stitched together nicely."</em>  
[BIMserver issues](https://github.com/opensourceBIM/BIMserver/issues/1081)
- 2 Bedingungen, die gleiche Entitäten betreffen sind nicht in einer Abfrage kombinierbar (Schlussfolgerung, da bisher nichts gegenteiliges gefunden wurde)


## Abfragen

### einfachste Abfrage: Alle Elemente einer Entität ausgeben
- `includeAllSubTypes` ist optional und schließt alle Subtypen einer Entität ein, z.B. `IfcWallStandardCase` bei `IfcWall`
- Ergebnis ist eine Datei mit allen gesuchten Entitäten, ohne weiteren Informationen wie `IfcPlacement`, `Representation` oder `OwnerHistory` 
```shell
{
  "type": {
    "name": "IfcWall",
    "includeAllSubTypes": true
  }
}
```
Ergebnis:
```shell
#1= IFCWALL('1nOs6Hg0v9fR$sLR1LjIyX',$,'opgaand werk',$,$,$,$,'71636191-A80E-49A5-BFF6-55B055B52F21');
#2= IFCWALLSTANDARDCASE('1bxNK1wJ15XRDckLWQ$BAb',$,'opgaand werk',$,$,$,$,'65ED7501-E930-4585-B366-B9581AFCB2A5');
...
```

### nur spezielle Entitäten anhand ihrer GUID ausgeben
- GUID's werden als Array angegeben 
```shell
{
  "guids": [
    "2cIQdivwH0euQ3BKDTFgOA",
    "3RaVPvaOf64eZBU6WKpwMU",
    "0u4wgLe6n0ABVaiXyikbkA"
  ]
}
```

Ergebnis:
```shell
#1= IFCWALL('2cIQdivwH0euQ3BKDTFgOA',$,'buitenblad',$,$,$,$,'A649A9EC-E7A4-40A3-8683-2D435D3EA60A');
#2= IFCWINDOW('3RaVPvaOf64eZBU6WKpwMU',$,'merk B1-R',$,$,$,$,'DB91F679-918A-4612-88CB-786814CFA59E',1850.,1210.);
#3= IFCBUILDINGSTOREY('0u4wgLe6n0ABVaiXyikbkA',$,'01 eerste verdieping',$,$,$,$,$,.ELEMENT.,3000.);
```

### Entität mit Geometrie, Hierarchie, Platzierung und Allgemeinen Daten
- Verwendung von vorgefertigten Teilabfragen aus den Bibliotheken
```shell
{
  "guid": "2cIQdivwH0euQ3BKDTFgOA",
  "includes": [
    "ifc2x3tc1-stdlib:ContainedInStructure",
    "ifc2x3tc1-stdlib:OwnerHistory",
    "ifc2x3tc1-stdlib:Representation",
    "ifc2x3tc1-stdlib:ObjectPlacement" 
   ]
}
```  

### Nur Entitäten eines Typs ausgeben, die einen bestimmten Wert bei einem Property haben
- z.B. nur Wände ausgeben, deren Property `IsExternal` auf `true` gesetzt ist, um die Außenwände eines Gebäudes zu erhalten
- dazu Abfrage des Properties in einem benannten PropertySet (hier: `Pset_WallCommon`) 
```shell
{
  "type": {
    "name": "IfcWall",
    "includeAllSubTypes": true
  },
  "properties": {
    "Pset_WallCommon": {
      "IsExternal": true
    }
  }
}
```  
```shell
{
  "type": {
    "name": "IfcWindow",
    "includeAllSubTypes": true
  },
  "properties": {
    "Pset_WindowCommon": {
      "ThermalTransmittance": 0
    }
  }
}
```  
```shell
{
  "properties": {
    "AC_Pset_RenovationAndPhasing": {
      "Renovation Status": "New"
    }
  }
}
```

### Abfrage mit Relation
- z.B. Abfrage aller Wände eines Wandtyps
- Abbildung der Relation `IfcRelDefinesByType` über verschachtelte `include`-Befehle, wobei nur ein spezielles Feld der jeweiligen Entität beachtet wird
- um zur Relation zu kommen, muss immer das inverse Attribute zur Definition verwendet werden (Inverse können sich zwischen IFC-Versionen unterscheiden)
- `outputType` kann dazu verwendet werden, um nur bestimmte Entitäten als Ergebnis aus einer Relation zu erhalten
- Definition der Relation im Ifc Standard:  
```shell
ENTITY IfcRelDefinesByType  
    RelatedObjects (invers: IsTypedBy)  IfcObject
    RelatingType (invers: 4: Types / 2x3: ObjectTypeOf) IfcTypeObject
```

```shell
{
  "type": "IfcWallType",
  "guid": "08K1MJQowOztIrU9vcfCAV",
  "include": {
    "type": "IfcWallType",
    "field": "ObjectTypeOf",
    "include": {
      "type": "IfcRelDefinesByType",
      "field": "RelatedObjects",
      "outputType": "IfcWall"
    }
  }
}
```  

### Abfrage aller Wände eines Stockwerkes
- für Abfragen über Entitäten ohne Geometrien (z.B. `IfcBuilding`, `IfcBuildingStorey`, ...) wird `Decomposes` statt `ContainedInStructure` verwendet
- 1. Abfrage liefert geforderte Ergebnisse, ist aber nicht in Viewern anzeigbar, weil Relationen fehlen
- 2. Abfrage behebt diese, ist dadurch aber wesentlich komplexer

```shell
{
  "type": "IfcBuildingStorey",
  "guid": "0u4wgLe6n0ABVaiXyikbkA",
  "includes": [
    "ifc2x3tc1-stdlib:Decomposes",
    {
      "type": "IfcBuildingStorey",
      "field": "ContainsElements",
      "include": {
        "type": "IfcRelContainedInSpatialStructure",
        "field": "RelatedElements",
        "outputTypes":  [
        {
          "name": "IfcWall", 
          "includeAllSubTypes": true
        }
        ], 
        "includes": [
          "ifc2x3tc1-stdlib:ContainedInStructure",
          "ifc2x3tc1-stdlib:OwnerHistory",
          "ifc2x3tc1-stdlib:Representation",
          "ifc2x3tc1-stdlib:ObjectPlacement" 
        ]
      }
    }
  ]
}
```  
```shell
{
  "type": "IfcBuildingStorey",
  "guid": "0u4wgLe6n0ABVaiXyikbkA",
  "includes": [
    "ifc2x3tc1-stdlib:Decomposes",			
    {
      "type": "IfcBuildingStorey",
      "field": "ContainsElements",
      "include": {
        "type": "IfcRelContainedInSpatialStructure",
        "field": "RelatedElements",
        "outputTypes":  [
        {
          "name": "IfcWall", 
          "includeAllSubTypes": true
        }
        ], 
        "includes": [
          "ifc2x3tc1-stdlib:ObjectPlacement",
	        {
            "type": "IfcProduct",
            "fields": [
              "Representation", 
              "HasAssociations"
            ],
            "outputTypes": [
              "IfcProductDefinitionShape", 
              "IfcRelAssociatesClassification"
            ],
            "includes": [
			        {
				        "type": "IfcRelAssociatesClassification",
				        "field": "RelatingClassification",
				        "includes": [
                  "ifc2x3tc1-geometry:IfcClassificationReference"
                ]
			        },
			        {
                "type": "IfcProductRepresentation",
                "field": "Representations",
                "includes": [
                  "ifc2x3tc1-geometry:IfcStyleModel",
                  "ifc2x3tc1-geometry:IfcStyledRepresentation",
                  "ifc2x3tc1-geometry:IfcRepresentation",
                  "ifc2x3tc1-geometry:IfcBooleanResult",
                  "ifc2x3tc1-geometry:IfcShapeModel",
                  "ifc2x3tc1-geometry:IfcShapeRepresentation",
                  "ifc2x3tc1-geometry:IfcTopologyRepresentation"
                ]
              }
            ]
          }
        ]
      } 
    }
  ]
}
```  
- über erstes `outputTypes` lassen sich auch weitere Elemente, z.B. Fenster abfragen (generell: `IfcBuildingElement`)


### Abfrage über eine Bounding Box
- mit der Bounding Box bestehend aus einem Startpunkt sowie Breite, Höhe und Tiefe können Entitäten in einem bestimmten Bereich gesucht werden
- mit dem optionalen `partial` können auch Elemente gewählt werden, die nur teilweise in der Bounding Box liegen

```shell
{
  "type": "IfcWall",
  "inBoundingBox": {
    "x": 8000,
    "y": 12000,
    "z": 3000,
    "width": 5000,
    "height": 5000,
    "depth": 1000,
    "partial": true
  }
}
```


## Issues, Tipps und Tricks für valide IFC Dateien

- 100% valide Ifc Datein können mit dem BIMserver nicht erzeugt werden, mit ein paar Anpassungen der Abfrage könne sie aber weitestgehend in Viewern betrachtet und weiterverwendet werden

- Time Exponent ist nicht gesetzt:  
Time Exponent auf 1 ändern  
`#12905= IFCCONVERSIONBASEDUNIT(#12909,.TIMEUNIT.,'Year',#12910);`  
`#12909= IFCDIMENSIONALEXPONENTS(0,0,1,0,0,0,0);`

- `IFCRELASSOCIATESCLASSIFICATION` sorgt oft dafür, dass IFC Datei nicht gelesen werden kann, daher ausschließen oder fehlende Entitäten  
`IfcClassificationReference` zu `IfcProduct` hinzufügen:
```shell
{
  "type": "IfcRelAssociatesClassification",
  "field": "RelatingClassification",
  "includes": [
    "ifc2x3tc1-geometry:IfcClassificationReference"
  ]
},
```

- beim Export aus dem BIMserver ist generell keine `ViewDefinition` gesetzt

- zusätzlich Elemente in `IfcCurtainWall` ausgeben   
`IfcCurtainWall` in `outputTypes` und in nachfolgendes `includes` folgendes einfügen:
```shell
{
  "type": "IfcCurtainWall",
  "field": "IsDecomposedBy",
  "include": {
    "type": "IfcRelAggregates",
    "field": "RelatedObjects"
  }
}
```

- `ifc2x3tc1-stdlib:AllProperties` funktioniert im Docker BIMserver nicht - Warum?
- für Verwendung stattdessen zugehörige Abfrage aus Bibliothek verwendet


Abfragen:

* [X] Alle Bauelemente eines Types
* [X] Alle Bauelemente einer Klasse
* [X] Alle Bauelemente mehrer Klassen (Kommagetrennte Liste)
* [X] Alle Bauelemente in einer Bounding Box
* [X] Bestimmte Bauelemente in einer Bounding Box (BoundingBox um types erweitern)
* [X] Alle Wände in einem Stockwerk
* [X] Alle Bauelemente in einem Stockwerk
* [X] Alle Außenwände
* [X] Alle Properties eines oder mehrer Bauelemente durch Angabe von Guis oder Klassen
* [X] Alle Bauelemente mit einem bestimmten Property
