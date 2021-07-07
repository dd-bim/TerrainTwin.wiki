### Admin Server (Port:`9092`)

- Spring Dashboard zum Monitoring aller laufenden Services
-  Funktionen: 
     - zeigt, ob Service ordnungsgemäß läuft (Service ist healthy/unhealthy)
     - Anzahl der Instanzen eines Service
     - gibt Logs aus
     - Logging Level kann geändert werden 
     - zeigt Endpunkte
     - ...
- Erweiterung mit Spring Mail ermöglicht Benachichtigungen per Mail, wenn sich Status eines Service ändert (Benachichtigung auch per Telegram, Slack, ... möglich)

![Admin Server Dashboard](../images/AdminServer.PNG)

z.Z. noch keine ständige Ausgabe aller Logs, GraphDB Import Service ist unhealthy, obwohl er funktioniert