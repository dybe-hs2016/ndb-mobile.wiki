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
|   02   |   Titel   |   Titel der Noten   |   varchar   |
|   03   |   Komponist   |   Vor- und Nachname des Komponisten; Vernküpfung zu Stammdaten Komponist   |   1:n   | <!-- 03 udn 04 können vielleicht sogar als array zusammengelegt werden -->
|   04   |   Signatur   |   Signatur des physischen Originals   |   varchar   |
|   05   |   Instrumente   |   Auswahl aus Liste, mehr als ein Wert kann zugeteilt werden   |   n:m   |
|   06   |   x   |   x   |   x   |



# Dokumentation TBD
* ER-Diagramm
* UML-Klassendiagramm
