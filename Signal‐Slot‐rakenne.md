# Tapahtumien käsittely

Useimmat graafiset käyttöliittymät perustuvat **Event Loop** -malliin. Sovelluksen suorittaminen käynnistää hiiren ja näppäimistön käyttöä seuraavan ikuisen silmukan. Kun käyttäjä tekee hiirellä, näppäimistöllä tai jollain muulla syöttölaitteella jonkin toiminnon, Event Loop rekisteröi sen. Tyypillisiä tapahtumia ovat hiiren painikkeen painamiset tai näppäimistön käyttäminen jonkin käyttöliittymäelementin (QtWidget) yhteydessä. Ohjelmoija voi määritellä tapahtuman lähettämään ns. **signaalin**, johon ohjelma voi reagoida suorittamalla jonkin toiminnon. Toiminto määritellään ns. slotin avulla. Käytännössä slot on metodi, jonka suorituksen signaali käynnistää. Seuraavassa esimerkissä on määritelty signaali, joka annetaan silloin, kun QlineEdit-vimpaimesta poistutaan muokkauksen päätteeksi:

![signalSlot rakenne](https://github.com/HennaSalla/PythonYmparisto/blob/dev-code128B/Docs/Pictures/signalSlot.drawio.png)

```python
# Define a signal rised by leaving firstNameLineEdit element alfter editing it
self.firstNameLineEdit.editingFinished.connect(self.beautifyFirstName)

# Define a slot ie. a method to call when the signal is rised
def beautifyFirstName(self):
    self.firstNameLineEdit.text().title()
```

Slot:n metodi muuttaa etunimen alkukirjaimet isoiksi. Metodille ei ole määritelty muita argumentteja kuin luokasta myöhemmin luotavaan olioon viittaava self.

Jos metodille on tarpeen välittää parametreja, joudutaan käyttämään välittävää metodia, koska connect-metodi välittää editingFinished-tapahtumasta useita eri tietoja. Ne aiheuttavat ajonaikaisen virheen, mikäli slot-metodi käytää muita argumentteja self:n lisäksi. Seuraavassa esimerkissä slot-metodille halutaan välittää parametrina elementin tiedot:


```python
# Define a signal rised by leaving firstNameLineEdit element alfter editing it
self.firstNameLineEdit.editingFinished.connect(self.agentMehtod)

# Define a slot ie. a intermediate method to call when the signal is rised
def agentMethod(self):
    
    # Call the real method with an element argument
    self.beautifyLineEdit(self.firstNameLineEdit)


# Define the actual method with an argument
def beautifyLineEdit(self, element):
    element.text().title()
```

Koodia voi tarvittaessa lyhentää kirjoittamalla agenttimetodin anonyyminä funktiona signaalin määritykseen:

![lambda merkintä](https://github.com/HennaSalla/PythonYmparisto/blob/dev-code128B/Docs/Pictures/lambadaSignalSlot.drawio.png)

```python
  self.lastNameLineEdit.editingFinished.connect(lambda: self.beautifyElement(self.firstNameLineEdit))
```

`lambda` korvaa välittäjämetodin `agentMethod`. `connect`-metodi kutsuu `lambda`-funktiota, joka puolestaan kutsuu lopullista `beautifyElement`-metodia ja välittää sille parametrina käsiteltävän `firstNameLineEdit`-elementin. Lambda-funtio on kuitenkin aina kirjoitettava yhdelle riville, jolloin se ei voi sisältää kehittyneitä rakenteita.