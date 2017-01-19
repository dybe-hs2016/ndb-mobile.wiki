<!-- 04-Datenbank --> 
<!-- CREATOR: Tobias Buchinger -->
<!-- DATE: 2016.11.02 --> 

[img01-jpg]: https://github.com/dybe-hs2016/ndb-mobile/wiki/_images/beispiel-metadaten.jpg "Beispiel Metadaten"
[img02-jpg]: https://github.com/dybe-hs2016/ndb-mobile/wiki/_images/erklaerung1.jpg "Datenbankfelder1" 
[img03-jpg]: https://github.com/dybe-hs2016/ndb-mobile/wiki/_images/erklaerung2.jpg "Datenbankfelder2"
[img04-jpg]: https://github.com/dybe-hs2016/ndb-mobile/wiki/_images/erklaerung3.jpg "Datenbankfelder3"
[img05-jpg]: https://github.com/dybe-hs2016/ndb-mobile/wiki/_images/funktionen.jpg "Weitere Erklärungen"

# Datenbank Konzept

## Relationale mysql DB vs. JSON DB
### MySQL
Vorteile: Bereits in WTA1 erste Kenntnisse erlernt und angewandt. <br>
Nachteile: Es wird aufwändig. Die SQL-Befehle für die Suchabfragen, Formulare und Detailansichten müssten alle neu geschrieben werden, da für die neuen Szenarios noch neue Tabellen hinzugefügt wurden. Da neu auch eine Userverwaltung hinzukommt, müsste auch dies noch eingebaut werden.

### JSON
Vorteile: JSON bietet eine einfache Struktur und Handhabung. <br>
Nachteile: Da wir noch nie mit JSON gearbeitet haben, muss die ganze Handhabung für Formulare, Suchabfragen etc. erst erarbeitet werden. Wie die Ganze Weiterverarbeitung mit jQuery aussieht ist auch nicht klar.

### Fazit
Es braucht beides sehr viel Zeit. Schlussendlich wäre beides irgendwie machbar. Da wir mehr Kenntnisse und bereits minimale Erfahrung mit MySQL haben, schlage ich die Arbeit mit MySQL vor.


# Metadatenkonzept
##Beispiel

|   Titel | Church Sonata D-Dur |
|:------------- |:-------------| 
|   Komponist | Wolfgang Amadeus Mozart |
|   Verlag | Schott |
|   Epoche | Wiener Klassik (1760-1825) |
|   Instrument(e) | Orgel   |
|   Stil   | Klassik   |
|   Schwierigkeitsgrad   | -   |
|   Anlass   | -   |
|   Link zu Musikstück   | [Link] (https://www.youtube.com/watch?v=5ZMtn1Y1t00)   |
|   Link zu Noten   | -   |
|   Komentar   | Einfach zu spielendes Werk   |


## Metadatenfelder

|       |   Feldname im Formular   |   Feldname bei der Programmierung   |   Inhalt   |   Realisierung/Programmierung   |
|:----  |:------- |:------  |:-------------| :-------------| 
| *     | Titel | *title* | Titel der Noten | Textfeld und Überprüfung, ob Titel bereits vorhanden |
|       | Vorname des Komponisten | *firstname* | Vorname des Komponisten | dito |
|       | Nachname des Komponisten | *name* | Nachname des Komponisten | dito |
|       | Verlag | *publisher* | Verlagsname | dito |
|       | Signatur | *signature* | Signatur, wo die Noten physisch liegen <br> allenfalls wäre auch toll, wenn die Noten digital auf dem Compi sind, dass hier der Dateipfad angegeben werden könnte  | Textfeld und Option (keine Angabe) um keine Signatur anzuwählen <br>
																				Überprüfung, ob Signatur bereits vorhanden ist (müsste irgendwie für jeden Benutzer anders sein… Da nicht jeder die Noten gleich geordnet hat…)<br>
																				Tooltip um zu erklären was hier gemeint ist |
 


|   Epoche | Wiener Klassik (1760-1825) |
|   Instrument(e) | Orgel   |
|   Stil   | Klassik   |
|   Schwierigkeitsgrad   | -   |
|   Anlass   | -   |
|   Link zu Musikstück   | https://www.youtube.com/watch?v=5ZMtn1Y1t00   |
|   Link zu Noten   | -   |
|   Komentar   | Einfach zu spielendes Werk   |


![Datenbankfelder1][img02-jpg]
![Datenbankfelder2][img03-jpg]
![Datenbankfelder3][img04-jpg]

## Weitere Erklärungen dazu
![Weitere Erklärungen][img05-jpg]

# Dokumentation TBD
* ER-Diagramm
* UML-Klassendiagramm
