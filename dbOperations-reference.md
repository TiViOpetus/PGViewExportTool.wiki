# DBOPERATIONS-module

`dbOperations.py` on moduuli, joka tarjoaa perustyökalut tietonannan objektien käyttämiseen. Moduuli perustuu `Psycopg2`-kirjastoon.Se sisältää seuraavat luokat:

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
Palvelimen nimenä `server` voi käyttää palvelimen nimeä tai IP-osoitetta.

### Ominaisuudet

| Ominaisuus (kenttä) | Sisältö |
|---|---|
`self.server` | Palvelimen nimi tai IP-osoite
`self.port` | Palvelimen käyttämä porttinumero
`self.databaseName` | Tietokannan nimi
`self.userName` | Käyttäjätunnus
`self.password` | Tunnukseen liitetty salasana
`self.connectionString` | Edellisistä tiedoista muodostettu yhteysmerkkijono

### Metodit

Luokasta muodostetuilla olioilla on seuraavat metodit

Metodit:

* `addToTable(self, table: str, data: dict) -> None` : Lisää tauluun _table_ tiedot sanakirjasta _dict_

* `deleteRowsFromTable(self, table, criteriaColumn, criteriaValue) -> None` : Poistaa taulusta _table_ rivit , joissa sarakkeen _criteriaColumn_ arvo on_criteriaValue_ 

* `filterColumsFromTable(self, table: str, columns: list, filter:str) -> list | None` : Lukee taulusta _table_ suodatusehdot _filter_ täyttävät  rivit ja näyttää määritellyt sarakkeet _columns_

* `filterDistinctColumsFromTable(self, table: str, columns: list, filter:str) -> list | None` : Lukee taulusta tai näkymästä ainutkertaiset tietueet eli jättää kaksoisarvot pois

* `getColumnNames(self, table: str) -> list` : Hakee taulun tai näkymän sarakkeiden nimet

* `getPgTimestamp(self) -> str` : Hakee tietokantapalvelimelta aikaleiman ja muuntaa sen Python-muotoon

* `modifyTableData(self, table: str, column: str, newValue, criteriaColumn: str, criteriaValue) -> None` : Muokataan taulun _table_ sarakkeen _colunm_ arvoksi _newValue_, kun ehtosarkkeen _criteriaColumn_ arvona on _criteriaValue_

* `readAllColumnsFromTable(self, table: str) -> list | None` : Lukee taulun _table_ kaikkien sarakkeiden tiedot

* `readColumsFromTable(self, table: str, columns: list) -> list` : Lukee taulusta _table_ listana _columns_ annettujen sarakkeiden tiedot

* `updateBinaryField(self, table: str, column: str, criteriaColumn: str, criteriaValue, data) -> None` : Päivitetään taulun _table_ binäärisaraketta _column_, kun ehtosarakkeen _criteriaColumn_ arvona on _criteriaValue_, binääritieto on _data_-argumenttina



### addToTable
`addToTable(self, table: str, data: dict)`-metodilla lisätään sanakirjan tiedot taulun uudeksi tietueeksi. Sanakirjan avaimet ovat samat kuin taulun sarakkeiden nimet. Seuraavassa esimerkissä lisätään tauluun `asiakas` sarakkeiden `etunimi` ja ?`sukunimi` arvot

Esimerkki:

```python
settingsDictionary = {'server': 'localhost',
                      'port': '5432',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty7'}

dbConnection = dbOperations.DbConnection(settingsDictionary)
dbConnection.addToTable('asiakas', {'etunimi': 'Erkki', 'sukunimi': 'Esimerkki'})
```

### filterColumsFromTable
`filterColumsFromTable(self, table: str, columns: list, filter:str)`-metodi palauttaa annetun ehdon täyttävän tulosjoukon, jonka sarakkeet on määritelty metodin argumentteina. `filter`-argumentti määritellään FString-komennolla, jotta merkkijonoihin saadaan SQL:n vaatimat puolilainausmerkit `'`

Esimerkki:

```python
settingsDictionary = {'server': 'localhost',
                      'port': '5432',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty7'}

dbConnection3 = dbOperations.DbConnection(settingsDictionary)
filterText = f"etunimi = 'Jakke'"
results = dbConnection3.filterColumsFromTable('asiakas', ['etunimi', 'sukunimi'], filterText)
print(results)
```
### modifyTableData
`modifyTableData(self, table: str, column: str, newValue, criteriaColumn: str, criteriaValue)`-metodin avulla voidaan päivittää taulun _table_ ehdot täyttävien tietueiden sarakkeen _column_ uudeksi arvoksi _newValue. Ehto määritellään sarakkeen _criteriaColumn_ arvon _criteriaValue_ perusteella. `criteriaValue` ja `newValue` argumentit määritellään FString-muodossa, jotta merkkijonoihin saadaan tarvittaessa SQL:n edellyttämät puolilainausmerkit `'`.

Esimerkki:

```python
settingsDictionary = {'server': 'localhost',
                      'port': '5432',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty7'}

dbConnection4 = dbOperations.DbConnection(settingsDictionary)

criteriaValue = f"'Essi'"
newValue = f"'Eräjärvi'"
dbConnection4.modifyTableData('asiakas', 'sukunimi', newValue, 'etunimi', criteriaValue)
```
### readAllColumnsFromTable
Metodi palauttaa listan (list), jonka jäseninä on monikoita (tuple)

```python
dbConnection2 = dbOperations.DbConnection(settingsDictionary)
asiakasLista = dbConnection2.readAllColumnsFromTable('asiakas')
print(asiakasLista)
```

Esimerkin koodi tulostaa seuraavat tiedot: `[('Erkki', 'Esimerkki'), ('Essi', 'Esimerkki')]`

### updateBinaryField
`updateBinaryField(self, table: str, column: str, criteriaColumn: str, criteriaValue, data)`-metodin avulla päivitetään binääritietoja sisältävää saraketta. Binääritietona (data) voi olla esim. kuvatiedosto tai äänitiedosto. Psycopg2-kirjasto tallentaa tiedot aina monikkoina. Metodia käytettäessä ei tarvitse käyttää monikoita. Sisäisesti metodi käyttää monikkoa seuraavalla tavalla:

```python
# Määritellään f-stringin avulla lopullinen SQL-lause, paikkamerkki %s korvautuu binääritiedolla data
sqlClause = f'UPDATE {table} SET  {column} = %s WHERE {criteriaColumn} = {criteriaValue}'

# Suoritetaan SQL-lause ja lisätään data-muuttuja monikkona käyttäen sulkuja ja pilkkua
cursor.execute(sqlClause, (data,))
```

Seuraavassa esimerkissä päivitetään auton kuva auto-taulussa, jonka rekisterinumero on XYZ-123. Auton kuva on luettu muuttujaan pictureData

```python
numberPlate = 'XYZ-123'
dbConnection3 = dbOperations.DbConnection(settingsDictionary)
dbConnection3.updateBinaryField('auto', 'kuva', 'rekisterinumero', f"'{numberPlate}'", pictureData)
```
Huomaa, että esimerkissä rekisterinumeron pitää olla SQL-merkkijono, jossa on puolilainausmerkit.