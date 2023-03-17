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

## Uuden tiedoston luominen
Perinteistä tapaa noudattaen uusi tiedosto voidaan luoda seuraavasti:

```python
# Luodaan tiedosto
file_to_use = open('kuntoilijat.json', 'x')
file_to_use.close() # Suljetaan tiedosto operaation jälkeen
```
## Sanakirjan tallennus JSON-tiedostoksi

Perinteisellä tavalla toteutettu tallennus näyttää seuraavalta:

```python
# Kirjoitetaan tiedostoon JSON-objekti
file_to_use = open('kuntoilijat.json', 'w')
json.dump(jumppari, file_to_use) # Muutetaan sanakirja JSON-muotoon ja tallennetaan se
file_to_use.close() # Suljetaan tiedosto
```

## JSON-tiedoston lukeminen takaisin sanakirjaksi

Perinteisellä tavalla toteutettuna lukuoperaatio on seuraava:

```python
# Luetaan JSON-objekti tiedostosta
file_to_use = open('kuntoilijat.json', 'r')
data = json.load(file_to_use) # Luodaan ja muunnetaan alkuperäiseen muotoon
file_to_use.close() # Suljetaan tiedosto
print(data)
```

## Tiedostoon lisäämienn with-rakenteen avulla

Seuraavassa esimerkissä on käytetty `with`-rakennetta, joka huolehtii automaattisesti tiedoston sulkemisesta ja muistin siistimisestä kirjoitusoperaation jälkeen:

```python
# Lisätään toinen JSON-objekti tiedoton loppuun
with open('kuntoilijat.json', 'a') as file_to_use:
    json.dump(jumppari2, file_to_use)
``` 
