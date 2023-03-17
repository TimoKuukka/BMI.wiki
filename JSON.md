# Javascript Object Notation
JSON on menetelmä objektin ominaisuuksien tallentamiseen avain-arvo-pareina. JSON-objektit ovat tekstimuotoisia (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai objekteista muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python sanakirjan tallennus JSON-muotoon

```python
# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}

# Luodaan JSON-merkkijono (objekti)
json_jumppari = json.dumps(jumppari)
print(json_jumppari)
```

JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia `json.dump(data, file)`, jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Tiedosto on valmisteltava ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraavassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:

Komento tai parametri | Tarkoitus
|---|---|
`open(file, mode)` | Avaa nimetyn tiedoston (file) haluttuun tilaan (mode)
`file.close()` | Sulkee tiedoston file
`'r'` | Lukutila (moodi = read) : tiedostoa voi vain lukea, mutta ei muokata
`'w'` | Kirjoitustila (write): tiedosto ylikirjoitetaan, vanhat tiedot häviävät
`'a'` | Lisäystila (append) : tallennus tapahtuu tiedoston loppuun, vanhat tiedot säilyvät
`'x'` | Luontitila(create): luo uuden tiedoston, antaa virheen, jos ennestään olemassa

Edellisiin moodeihin voidaan vielä yhdistää `t` tekstimuoto tai `b` -binäärimuoto. Tekstimuotoon oletus.