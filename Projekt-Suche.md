# Suche nach Projekten

Der search-service bietet 2 Funktionen an, um nach Projekten zu suchen. Einerseits über einen Cache im search-service und anderereseits über eine Query in der Datenbank.

## Regeln der Suche

Der Suchtext unterliegt folgender Struktur und Regeln:

- Wörter sind mit Leerzeichen getrennt voneinander

- Es wird in allen Feldern und Tags nach den angegebenen Wörtern gesucht.

- Um in spezifischen Feldern zu suchen, muss folgende Syntax genutzt werden:

  - <Feldname>="<suchwort>" <Feldname>="<suchwort>" <Feldname>="<suchwort>" ...	

- Wenn in spezifischen Feldern gesucht wird, gilt die Regeln, dass alle Wörter darin vorkommen müssen

- Für jeded Projekt wird eine Score ermittelt, basierend auf den Suchwörtern. Basierend darauf werden die Projekte sortiert.

- Die Rückgabe der Suche ist eine Liste von Projekten, wo nur die Projekt-id als Wert drin steht. Das Format ist "json".

- Ein Suchwort muss mindestens 2 Zeichen lang sein.

- Wenn ein Wort in einem Feld gefunden wurde, wird der Gesamt-Score des Projekt um den spezifischen Multiplikator Wert erhöht. (Addition)

  
##### **Multiplikator-Werte**
| Feldname                 | Wert |
| ------------------------ | ---- |
| Beschreibung             | 1    |
| Kurzbeschreibung         | 1    |
| Betreuer                 | 50   |
| Tag                      | 25   |
| Titel                    | 50   |
| Vorraussetzung           | 5    |
| Perfekte Übereinstimmung | 5    |

Wenn der Sonderfall der perfekten Übereinstimmung von Wort/Text und Feldname auftritt, wird der Wert mit dem Wert des Feldes multipliziert. Bei Tags pasiert dies je einzelnem Tag.



### Allgemein

Für beide Suchfuntkionen gilt:

Zuerst werden alle Wörter ermittelt und bezogen auf die Felder in Listen gesammelt.

# Suche von Projeken im Cache

Der Service lädt alle Projekte aus der Datenbank. Diese werden in einem Cache verwaltet, wobei dieser bei jedem import von neuen Projekten geupdatet wird.

Die gesamte Filter Logik wird in diesem Service basierend auf dieser Liste von Projekten durchgeführt.

Es gibt keine Datenbankanfrage bei der Ausführung der Suchfunktion.

Pagination wird in der Controller Funktion durchgeführt, nicht in der Service Klasse.

# Suche von Projekten mittels SQL

Es wird ein SQL prepared Statement vorbereitet und an die Datenbank gesendet. Das Ergebnis ist eine Liste von IDs. Diese Liste wird im Controller zu einer json Datei verarbeitet.

Pagination wird in der Datenbank durchgeführt, nicht in der Service Klasse.