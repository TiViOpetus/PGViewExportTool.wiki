# DBOPERATIONS-module

`dbOperations.py` on moduuli, joka tarjoaa perustyökalut tietonannan objektien käyttämiseen. Se sisältää seuraavat luokat:

| Luokka | Käyttötarkoitus |
|---|---|
`DbConnection` | Muodostaa yhteyden tietokantaan ja mahdollistaa datan CRUD-operaatiot (Create, Read, Update , Delete)

## DbConnection-luokka
Luokan avulla luodaan yhteysolio, jonka metodien avulla voidaan lisätä, lukea, muokata ja poistaa tietoja tietokannan tauluista.

### Muodostin

Konstruktorimetodi: `dbconnection = DbConnection(settingsDictionary)`, jossa _settingsDictinary_ on tietokannan yhteysmerkkijonoon tarvittavat tiedot avain-arvo-pareina.
 
Esimerkki:

```python
    settingsDictionary = {'server': 'localhost',
                      'port': '5433',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty'}
    dbconnection = DbConnection(settingsDictionary)
```

### Ominaisuudet

### Metodit