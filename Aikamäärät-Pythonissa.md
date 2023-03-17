# Päivämäärät ja kellonajat
Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön pythonin perusasennukseen kuuluvan kirjaston avulla.

## Päivämäärän muodostaminen

```python
import datetime # Pythonin sisäinen kirjasto aikamuotojen käsittelyyn.

year = 2023
month = 3
day = 17
date = datetime.datetime(year, month, day)
print(date)
```

## Kuluva päivä ja kellonaika

```python
# Kuluvan päivän ja kellonajan selvittäminen
just_now = datetime.datetime.now()
print(just_now)
```