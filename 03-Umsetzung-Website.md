<!-- 03-Umsetzung-Website --> 
<!-- CREATOR: Tobias Buchinger -->
<!-- DATE: 2016.11.02 --> 

# Page Structure
* Möglichst alle Elemente, die auf mehreren Seiten eingebunden werden sollen als eigene Datei ausgelagert werden.
* [2016.11.25] die einzelnen Pages hängen zu diesem Zeitpunkt wiefolgt zusammen:
 * 

# Links als Variablen

* Alle links werden in der Datei "strct.link.var.list.php" geführt und als php Variablen eingebunden. Damit können wir Redundanzen etwas vermindern.

* Links werden als php Variablen (Array) geführt

* Ein Link hat folgende Elemente:
 * $link
 * id: eindeutige Identifikaiton, um den Body dynamisch mittels jQerry einzubinden
 * name: Anzeigename (so wie der Link als Plain Text ausgegeben wreden soll)
 * url: Link Location (relativ zur Ordnerstruktur)
 * varname: PHP variablenname, um den Body "dynamisch" einzubinden

 * 
