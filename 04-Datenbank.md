<!-- 04-Datenbank --> 
<!-- CREATOR: Tobias Buchinger -->
<!-- DATE: 2016.11.02 --> 

[img01-jpg]: https://github.com/dybe-hs2016/ndb-mobile/wiki/_images/beispiel-metadaten.jpg "Beispiel Metadaten"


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
## Metadatenfelder

![Beispiel Metadaten][img01-jpg]

|   ID   |   Feldname   |   Beschreibung   |   Datentyp   |
|------|------|------|------|
|   x   |   x   |   x   |   x   |
|   01   |   ID   |   ID des Datensatzes HIDDEN   |   varchar/num   |
|   02   |   Signatur   |   Signatur des physischen Exemplars   |   varchar   |
|   03   |   Titel   |   Titel der Noten   |   varchar   |
|   04   |   Komponist   |   Vor- und Nachname des Komponisten; Vernküpfung zu Stammdaten Komponist   |   1:n   |
|   05   |   Jahr   |   Jahr der Publikation (Autopsie am Objekt)   |   varchar (um s.a. repräsentieren zu können, ausser man kann mit varchar keine Bereiche suchen?)   |
|   06   |   Epoche   |   x   |   x   |
|   07   |   Stil   |   x   |   x   |
|   08   |   Tonart   |   x-Dur / Y-Moll   |   x   |
|   09   |   Instrumente   |   Auswahl aus Liste, mehr als ein Wert kann zugeteilt werden   |   n:m   |
|   10   |   Schwierigkeitsgrad   |   x   |   x   |
|   11   |   Anlass   |   x   |   x   |
|   12   |   Link auf Aufnahme   |   (öffentlich)   |   x   |
|   13   |   Link zu Notenblatt   |   (privat)   |   x   |
|   14   |   Komentar   |   Bemerkungen oder Erläuterungen zum Stück   |   x   |

# Dokumentation TBD
* ER-Diagramm
* UML-Klassendiagramm
