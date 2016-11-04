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
|   03   |   Vorname des Komponisten   |      |   1:n   |
|   04   |   Nachanme des Komponisten   |      |   1:n   |
<!-- 03 udn 04 können vielleicht sogar als array zusammengelegt werden -->
|   05   |   Signatur   |   Signatur des physischen Originals   |   varchar   |
|   06   |   Instrumente   |   Auswahl aus Liste, mehr als ein Wert kann zugeteilt werden   |   n:m   |
|   07   |   x   |   x   |   x   |



# Dokumentation TBD
* ER-Diagramm
* UML-Klassendiagramm
