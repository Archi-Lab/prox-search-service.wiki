# Links

Alle Suchfunktionen-Links des search-service.

## Projektsuche

### Search Projects Cache Version

| URL            | /search/projects/{?size&page&searchText}                     |
| -------------- | ------------------------------------------------------------ |
| Beschreibung   | Es wird nach Projekten gesucht. Es wird in Cache in search-service gesucht. [Suchlogik](https://github.com/Archi-Lab/prox-search-service/wiki/Projekt-Suche) |
| Paging         | True                                                         |
| Eingabe Werte  | searchText=xxx xxx xxx Tag="xxx" Tag="xxx" Beschreibung="ccc" |
| Rückgabe Werte | Liste von IDs von Projekten                                  |

### Search Projects DB Query Version

| URL            | /search/sqlprojects/{?size&page&searchText}                  |
| -------------- | ------------------------------------------------------------ |
| Beschreibung   | Es wird nach Projekten gesucht. Es wird in der Datenbank mit einer Query gesucht. [Suchlogik](https://github.com/Archi-Lab/prox-search-service/wiki/Projekt-Suche) |
| Paging         | True                                                         |
| Eingabe Werte  | searchText=xxx xxx xxx Tag="xxx" Tag="xxx" Beschreibung="ccc" |
| Rückgabe Werte | Liste von IDs von Projekten                                  |

