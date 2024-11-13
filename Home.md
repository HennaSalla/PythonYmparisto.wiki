# Näytteenottosovelluksen suunnittelu ja toteutus

Tässä harjoituksessa luodaan sovellus, jonka avulla lääkäri voi kirjoittaa lähetteen laboratoriotutkimukseen. Laboratoriohoitaja taas käyttää sovellusta asiakkaan tietojen hakemiseen ja näytepakkausten viivakoodietikettien tulostamiseen.

## Sovelluksen ohjelmointi
Sovellus toteutetaan **Python**-ohjelmointikielellä. Tietokantana, johon asiakkaan ja tutkimuksen tiedot tallenetaan, toimii **PostgreSQL**-palvelin. Käyttöliittymä toteutetaan **Qt**:n työkaluilla. Sovelluksen moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
main.py | sovelluksen pääohjelma
labra.py | Käyttöliittymän pääikkuna
barcode.py | Code128B viivakoodien tarkistus ja muodostaminen
identityCheck2.py | Henkilötunnuksen tarkistus ja iän laskenta
sound.py | Sovelluksen äänet
dataBase.py | Tietokantayhteydet

Kirjastojen ja moduulien riipuvuudet ilmenevät seuraavasta kaaviosta. Vihreä väri tarkoittaa valmista kirjastoa. Sininen on itse koodattu moduuli ja violetti on QtDesignerilla luotu käyttöliittymätiedosto.

![Kirjastojen ja moduulien riippuvuudet](https://github.com/HennaSalla/PythonYmparisto/blob/dev-code128B/Docs/Pictures/Riipuvuudet.drawio.png)

_Kuvassa sovelluksen riippuvuusmalli. PyQt6-kirjasto on korvattu lopulisessa versiossa **PySide6**-kirjastolla_

## Tarvittavat kirjastot
Sovellus käyttää sekä Pythonin sisäisiä että erikseen ladattavia ulkoisia kirjastoja. Tärkeimmät ulkoiset kirjastot ovat `PySide6` käyttöliittymään ja `psycopg2` tietokantayhteksiin.

> :reminder_ribbon: Muista aina, kun lisäät ulkoisen kirjaston `pip install` komennolla, päivitä myös `requiremensts.txt` tiedosto komenolla `pip freeze > requirements.txt`.

# Dokumentaatio ja muut lähteet

Seuraavassa taulukossa on joitakin sivustoja ja repositorioita, joista löytyy tietoa käytettävistä työkaluista.

| Linkki | Sisältö |
|---|---|
https://wiki.qt.io/Qt_for_Python | PySide6:n viralliset wiki-sivut
https://www.riverbankcomputing.com/software/pyqt/ | PyQt:n viraliset sivut
https://github.com/MikaVainio/hirvigui/wiki | Harjoitus, jossa metsästysseuralle rakennettiin PyQt-sovellus ja tietokantayhteys