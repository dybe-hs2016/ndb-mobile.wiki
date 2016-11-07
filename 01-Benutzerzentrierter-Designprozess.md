<!-- 01-Benutzerzentriertes-Design --> 
<!-- CREATOR: Tobias Buchinger -->
<!-- DATE: 2016.11.02 -->

# Personas

## Beobachtungskategorien
 * Rolle:
   * Dirigent/-in
   * Zuhörer/-in
   * Musiker/-in
 * Stilrichtung
 * Instrument
 * Musikalische Ausbildung
 * Musikalischer Ausbildungsgrad
  * Laie
  * Amateur
  * Professionell
 * Aufstellung
  * Solo
  * Ensemble
  * Band
  * Orchester
 * Aufführungsort
 * Anlass

## Persona 1 : Maximilian von Briel
 * Rolle: Dirigent
 * Stilrichtung: Klassik / Kammermusik
 * Instrument: 
 * Musikalische Ausbildung: Klassisch
 * Musikalischer Ausbildungsgrad: Professionell
 * Aufstellung: Orchester, Solisten
 * Aufführungsort: Kirche
 * Anlass: Weihnachtskonzert

## Persona 2 : Dave Maier
 * Rolle: Musiker
 * Stilrichtung: Punk-Rock
 * Instrument: Gitarre / Vocals
 * Musikalische Ausbildung: keine
 * Musikalischer Ausbildungsgrad: Autodidakt
 * Aufstellung: Solo
 * Aufführungsort: Draussen, kleine Räume
 * Anlass: keiner

# Userstories

## Weihnachtskonzert: Noten Suchen
 Der Dirigent Maximilian von Briel hat den umfänglichen Auftrag erhalten, mit seinem kleinen Profi-Orchester, ein vielseitiges Weihnachtskonzert im Grossmünster Zürich durchzu führen. Dafür sucht er auf der Webseite nun Noten die sich eignen würde. Gerne würde er dazu unter anderem Werke von seinem Lieblingskomponisten Bach aufführen. Die aufzuführenden Werke sollen von Komponisten verschiedener Epochen sein und trotzdem eine Verbindung untereinander aufweisen. Er begibt sich auf die Webseite der Notendatenbank um Noten zu suchen und finden.

 * Anforderungen an die Suche (Zugriffspunkte):
  * Komponist
  * Thema (Weihnachten)
  * Instrumenalisierung (Orchester)
  * Epoche/Zeit 

 * Benutzte Pages:
  * Index.php
  * suche.php
  * suchergebnis_auflisten.php
  * detail.php 

 * Neue Anfroderungen an die Datengrundlage:
  * Mehrere Instrumente in der Suche kombinierbar (n:m-Beziehung)
  * Neue Tabelle Epoche/Zeit + Einbau in Suchstring
  * Neue Tabelle «Weihnachten» + Einbau in Suchstring
  * Erweiterte Suche

## Publikation: Noten erfassen
 Der Dirigent Maximilian von Briel schreibt an seinen ersten klassischen, neuzeitlichen, atonalen Kompositionen. Diese würde er gerne einem breiteren, musikinteressierten Publikum umsonst zur Verfügung stellen. Dazu egibt er sich auf die leicht auffindbare Webseite und kann ohne Registrierung die Metadaten der Noten publizieren.

 * Anforderungen an das Eingabeformular (Zugriffspunkte):
  * Komponist
  * Epoche/Zeit
  * Stil (klassisch, atonal) [eventuell als «Kommentarfeld»]

 * Benutzte Pages:
  * Index.php
  * einfuegen.php
  * detail.php
  * Neu: Bearbeitungsmodus (einfuegen_bearbeitungsmodus.php)

  * Neue Anforderungen an die Datenbank:
   * Neue Tabelle Epoche/Zeit
   * Neue Tabelle «Stil», eventuell als Kommentarfeld
   * Neue Felder im Formular: Epoche/Zeit und Stil

## Übungsmaterial: Noten Suchen
 Dave Maier spielt nun seit drei Jahren Gitarre. Ab diesem Monat geht er nicht mehr regelmässig in den Gitarrenunterricht und würde trotzdem gerne etwas Neues spielen. Am liebsten spielt er Punk-Rock-Songs. Er geht auf die Webseite und sucht nach neuen Noten, die er dann im Wohnzimmer für sich alleine oder allenfalls Kollegen performen kann. Die Noten sind leicht und tönen nach viel.

 * Anforderungen an die Suche (Zugriffspunkte):
  * Stil
  * Instrument
  * Schwierigkeitsgrad

 * Benutzte Pages:
  * Index.php
  * suche.php
  * suchergebnis_auflisten.php
  * detail.php

 * Neue Anforderungen an die Datenbank:
  * Mehrere Instrumente möglich (n:m-Beziehung)
  * Neue Tabelle Stil + Einbau in Suchstring
  * Neue Tabelle Schwierigkeitsgrad + Einbau in Suchstring
  * Erweiterte Suche

## Sommerlager: Benutzerfeedback
 Dave Maier hat letzte Woche im Sommerlager am Lagerfeuer den Song «Country Roads» gespielt. Im Sommerlager waren viele Jugendliche im Alter von 14-15 Jahren dabei. Der Song kam bei den Lagerteilnehmern gar nicht gut an, da sie so «hoch» singen mussten. Nun möchte er dies auf der Webseite kundtun und nachschauen, ob noch andere Noten in anderen Tonarten zu diesem Song vorhanden sind.

 * Anforderungen an die Suche (Interaktion):
  * Tonart
  * Kommentare

 * Benutzte Pages:
  * Index.php
  * suche.php
  * suchergebnis_auflisten.php
  * detail.php
  * Neu: Kommentarfunktion

 * Neue Anfroderungen an die Datenbank:
  * Neue Tabelle Tonart (+ Suchstring)
  * Neue Tabelle oder Spalten für Kommentare

<!-- ## Feedback:
 * Wo können die Daten der Noten bezogen werden. (Nur Metadaten im Katalog).
 * Zu viele Informationen bei 1a.
 * Smartphone, Laptop oder Tablet hinzufügen.
 * Welchem Zweck dient die Weihnachten Tabelle? -->

# User Testing Mobile Website

# User Testing Desktop Websit

