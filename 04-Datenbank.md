<!-- 04-Datenbank --> 
<!-- CREATOR: Tobias Buchinger -->
<!-- DATE: 2016.11.02 --> 

# Datenbank Konzept

## Relationale mysql DB vs. JSON DB

# Metadatenkonzept
## Metadatenfelder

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
