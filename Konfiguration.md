# Konfiguration

Nach der erfolgreichen [Installation](Installation) steht die Erweiterung merger² in den Frontend-Modulen des Themes in der Rubrik "Verschiedenes" bereit und kann konfiguriert werden (siehe Bild).

[[/images/configuration_de.jpg|merger² Konfiguration]]

Mit der Konfiguration wird für das Merger²-Modul festgelegt, welche Inhalte nach welchen Bedingungen angezeigt werden sollen. Inhalte beziehen sich auf Artikel und Frontend-Module. Dabei kann nicht nur ein Element mit einem Inhaltstyp mit einer Bedingung konfiguriert werden, sondern ein ganzes Set an Inhaltstypen und Bedingungen. Mit der Auswahl eines Modus wird die Abarbeitung der einzelnen Einträge eines Regelsets bestimmt.

## Modus

Der Modus bestimmt, auf welche Weise ein Set aus Bedingungen ausgewertet wird. Die Bedingungen werden der Reihe nach "von oben nach unten" abgearbeitet. Es stehen drei Modi zur Auswahl:


Auswahl | Beschreibung
----------------------------|------------------------------------------
**Alle auswerten**| Hier werden - wie der Name sagt - alle Bedingungen eines Regelsets abgearbeitet bzw. ausgewertet.
**Bis zum Ersten, dessen Bedingung als "falsch" ausgewertet wird.**| Die Abarbeitung des Regelsets, wenn die erste Bedingung als "falsch" auswertet wird - das kann z.B. die Auswertung nach den Plattformen (platform(\<Typ>)) in einer bestimmten Reihenfolge sein, und wenn die erste Bedingung "falsch" ist, wird die Auswertung beendet
**Bis zum Ersten, dessen Bedingung als "wahr" ausgewertet wird.**| Abarbeitung des Regelsets, wenn die erste Bedingung als "wahr" auswertet wird - das kann z.B. die Auswertung nach der root-ID (root(\<ID>))sein, und wenn anschließend keine Auswertung der übrigen Bedingungen notwendig ist.
## Inhalte und Bedingungen

In diesem Konfigurationsbereich können verschiedene Inhaltstypen mit Ansichtsbedingungen versehen und diese in einem komplexen Regelset kombiniert werden. Es können mehrere Eintragungen eingerichtet werden, deren Abarbeitung nacheinander erfolgt. Die Abarbeitung wird je nach eingestelltem Modus gestoppt.

Für die Arbeit mit den Artikeln ist es günstig, die Aufteilung des Contents in verschiedene Artikel vorzunehmen. Häufig findet man pro Layout-Spalte nur einen Artikel, welcher alle gewünschten Inhaltselemente aufnimmt. Für eine gezielte Steuerung der Anzeige ist die Aufteilung in mehrere Artikel notwendig, da nur diese z.B. vererbt werden können.

Ideen für Einstellungen und den Einsatz des merger² sind in den [Beispielen](Beispiele) zu finden.

### Inhalte

Auswahl | Beschreibung
----------------------------|------------------------------------------
**Artikel**| Ausgehend von der aktuell angezeigten Seite, wird ein dort vorhandener Artikel angezeigt.  Die Zuordnung des Artikels zu einer Layoutspalte wird vom merger² übrschrieben, so dass im Layout statt die Auswahl "Artikel" nun nur noch das merger²-Modul notwendig ist. Die Anzeige kann über die Bedingungen gesteuert werden.
**Artikel von Elternseite erben**| Ausgehend von der aktuell angezeigten Seite, wird in der Elternseite nach einem Artikel gesucht. Hat dieser Artikel die Option "vererbbar" gesetzt, wird dieser angezeigt. Die Anzeige kann über die Bedingungen gesteuert werden.
**Artikel von Elternseite bis zur Wurzel erben**| Ausgehend von der aktuell angezeigten Seite, wird in der Elternseite nach einem Artikel gesucht - wird dort keiner gefunden wird der Seitenbaum bist zur Wurzelseite nach einem Artikel verfolgt. Hat dieser Artikel die Option "vererbbar" gesetzt, wird dieser angezeigt. Die Anzeige kann über die Bedingungen gesteuert werden.
**Artikel der Seite <em>oder</em> Artikel von Elternseite erben**| Diese Option ist eine Zusamenführung aus "Artikel" und "Artikel von Elternseite erben". Die Anzeige kann über die Bedingungen gesteuert werden.
**Artikel der Seite <em>oder</em> Artikel von Elternseite bis zur Wurzel erben**| Diese Option ist eine Zusamenführung aus "Artikel" und "Artikel von Elternseite bis zur Wurzel erben". Die Anzeige kann über die Bedingungen gesteuert werden.
**Module**| Bei dieser Option kann ein angelegtes FE-Modul aus allen vorhandenen Themes ausgewählt werden. Die Anzeige kann über die Bedingungen gesteuert werden.

### Bedingungen

Die Bedingungen bestimmen, ob ein Inhalt angezeigt wird oder nicht. Jede Bedingung ist ein Ausdruck, der verschiedene Funktionen enthalten kann. Die Funktionen können kombiniert werden mit

* **&&** als AND
* **||** als OR
* **!** als NOT.

Folgende Funktionen stehen für die Bedingungen zur Verfügung (siehe auch [Reference](README#condition-reference)):

Funktion | Parameter | Beschreibung
---------|---------------------------|---------------------------------
**articleExists**|**column** Spalten- oder Sektionname.<br>**includeUnpublished** Wenn "true", werden auch unveröffentlichte Artikel ausgewertet.|Testet, ob ein Artikel in einer Spalte oder Sektion existiert;<br>z.B. articleExists(main) oder articleExists(right,1)
**children**|**count** Anzahl der Kinderseiten<br>**includeUnpublished** Wenn "true", werden auch unveröffentlichte Artikel ausgewertet.|Testet, ob eine Seite eine festgelegte Anzahl von Kinderseiten hat;<br>z.B. children(3)
**depth**|**value** Tiefe einer Seite mit Vergleichsoperator:<br> <, >, <= ,>= , !=, <>|Testet, ob eine Seite in einer bestimmten Tiefe/Ebene ist;<br>z.B. depth(>2) oder depth(=3) oder mit Verknüpfung: depth(>1) && depth(<=4)
**isMobile**|**cookieOnly** Wenn "true" wird nur der Wert TL_VIEW ausgewertet. Andernfalls könnte der User-Agent die mobile Ansicht aktivieren, wenn ein mobiles Layout vorhanden ist.|Testet, ob die Seite als mobile Variante ausgegeben wird;<br>z.B. isMobile() oder isMobile(1) - als Umkehrung: !isMobile()
**language**|**language** Sprache der Seite (ISO-Kürzel)| Testet die Sprache der Seite;<br>z.B language(en)
**page**|**pageId** Seiten-ID oder Alias|Testet eine Seite auf seine ID oder den Alias;<br>z.B. page(1) oder page(home)
**pageInPath**|**pageId** Seiten-ID oder Alias|Testet, ob eine Seite im Seitenpfad einer anderen Seite mit ID oder den Alias gehört;<br>z.B. pageInPath(1) oder pageInPath(home)
**platform**|**platform** Plattform-Typ: desktop, tablet, smartphone or mobile| Testet den Platform-Typ des Browsers;<br>z.B. platform(tablet)
**root**|**pageId** Seiten-ID oder Alias|Testet, ob eine Seite zu einer Wurzelseite gehört;<br>z.B. root(1) oder root(home)

## Template

In den Templateeinstellungen gibt es neben der Auswahl des Ausgabetemplates (merger_default.html5) noch eine Option "Container einfügen". Mit Aktivierung dieser Option, werden die Eingaben für eine CSS-ID/Klasse frei gegeben und die Ausgabe des Merger²-Moduls in einen Modul-Container (mod_merger2.html5) gesetzt.