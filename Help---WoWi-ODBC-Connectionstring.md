# ANLEITUNG   
_(Diese Anleitung wurde unter Windows 7 getestet.)_

 

Der Server Locationstring sollte in folgender 

Syntax geschrieben werden:

`DSN=dsnname;uid=benutzername;pwd=password`

**Beispiel:**

`Dsn=wowi_DBEcht;uid=admin;pwd=admin`

Der Anmeldestring wird jedoch automatisch zusammengebaut aus den Feldern darunter.

Den Benutzerdatenquellennamen kann man 

herausfinden, indem man die Systemsteuerung aufruft

und oben rechts nach ODBC sucht und dann 

in der erscheinenden Auswahl auf 

Datenquellen (ODBC) einrichten Klickt.

Er wird dort im Tab „Benutzer-DSN“ unter der Spalte „Name“ 

zusammen mit einem Treiber von Progress bzw. OpenEdge 

angezeigt. Sollte auf Ihrem Rechner noch keine ODBC-Quelle

für Wowi eingerichtet worden sein, können Sie das im ersten

Fenster beim WoWi – Aufruf nachholen. Klicken Sie dazu

mit der rechten Maustaste auf die Echtdatenbank und dann

auf ODBC-DSN anlegen.

![WOWI ODBC Screenshot](https://github.com/oerb/DTO/blob/master/OutlookAddIn-MailForm/Resources/WoWi-Access-ODBC.png)

