
![DTO Ribbon](https://github.com/oerb/DTO/blob/master/OutlookAddIn-MailForm/Help/Img/DTO-Ribbon.png)
Wenn man im DTO-Ribbon-Main auf den Button Meldung klickt öffnet sich das zentrale Meldungsfenster. In ihm kann man über die Button mit einem '?' in Wowi nach dem Passenden Datensatz suchen und ihn an der stelle einfügen.
Bei dem ein oder anderen Suchfenster kann man auf der Rechten Seite auch noch Suchbegriffe zur näheren Eingrenzung eingeben und mit Enter bestätigen oder auf die Lupe klicken.

Mit der Adressbasierten Suche ist es möglich im WoWi-Adressstamm eine Adresse auszuwählen und auf dieser Basis einen Mieter oder Kreditor auswählen. Beim Kreditor kann die Adresse auch ohne dass ein Kreditor zur Adresse existiert als Kreditor hinterlegt werden.

Bei den Datumsfeldern, soweit sie in den Einstellungen für das Formular angezeigt werden, kann man die Textmarken [Datum1] und [Datum2] befüllen. Die Textmarke [Datum2] wird außerdem im Archiv unter ErledigBis eingetragen. (Achtung diese Feld muss in Saperion vorhanden sein. Die in Datenbankfelder, die in Saperion vorhanden sein müssen kann man dem Projekt [SaperionComwraper](https://github.com/oerb/SaperionCOMwraper)) entnehmen. Dort stehen sie in der Classe1.cs .

![DTO Meldung erstellen](https://github.com/oerb/DTO/blob/master/OutlookAddIn-MailForm/Help/Img/DTO-Meldung.png)

Im Feld Subject kann man den Betreff erweitern. Dies ist aber anschl. auch noch möglich. Mit dem Button "erstellen" kann man jetzt die E-Mail vorausfüllen lassen um sie dann nach eigenem Bedarf zu erweitern und zu verändern.

Wenn man anschließend auf Senden geht, erscheint ein Fenster in dem man gefragt wird ob die E-Mail archiviert werden soll. Wenn man dieses mit Ja bestätigt und beim Archivieren in Saperion nichts schief geht erscheint ein weiteres Fenster, dass einen darüber informiert, dass das Archivieren erfolgreich war.

![DTO Mail Archivieren ](https://github.com/oerb/DTO/blob/master/OutlookAddIn-MailForm/Help/Img/DTO-ArchivierenBest%C3%A4tigen.png)

