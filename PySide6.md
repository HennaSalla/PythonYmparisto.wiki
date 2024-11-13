# PySide6-sovellus

Qt-yhtiö julkaisee Pyhton-pohjaisten Qt-sovellusten luontia varten PySide-kirjastoa. Sen avulla alunperin C++ ympäristöön tarkoitetut käyttöliittymäkomponentit saadaan toimimaan Python sovelluksissa. Käyttöliittymä voidaan luoda puhtaasti koodaamalla tai siten, että  käyttöliittymä piiretään QtDesigner tai QtCreator ohjelmien avulla. Ohjelmat tuottavat XML-pohjaisia käyttöliittymän kuvaustiedostoja. Microsoftin vastine tähän työhön on **XAML**, jota käsiteltiin WPF-sovellusten yhteydessä.

## Käyttöliittymätiedostot

Sovellus voi käyttää käyttöliitymäteidostoa käyttöliittymän piirtämiseen tai käyttöliittymätiedosto voidaan kääntää Python-koodiksi, jossa elementit ovat suoraan käytettävissä ja suurin osa IntelliSense-ohjeista on ohjelmoijan käytettävissä.

Seuraavassa esimerkissä on yksinkertainen käyttöliittymän `.ui`-kuvaustiedoston alku:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>MainWindow</class>
 <widget class="QMainWindow" name="MainWindow">
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>800</width>
    <height>1008</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>MainWindow</string>
  </property>
  <widget class="QWidget" name="centralwidget">
   <widget class="QLineEdit" name="lineEdit">
```

Käyttöliitymä koostuu ikkunoista, joiden sisällä on ns. vimpaimia (widget). Koodissa on määritelty sovelluksen pääikkuna (MainWindow) ja sen sisällä oleva tekstiruutu. Qt:ssa niitä kutsutaan QLineEdit-elementiksi. Elementille on anettu nimeksi `lineEdit`.

Käyttöliittymätiedoston avulla voidaan luoda sovellus seuraavan koodin avulla:

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISESTA
# =================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Tarvitaan mm. hakemistopolkujen käsittelyyn
import sys # Tarvitaan sovelluksen argumenttien käsittelyyn
from PySide6 import QtCore, QtGui, QtWidgets # Tärkeimmät Qt:n moduulit
from PySide6.QtUiTools import QUiLoader # Tarvitaan käyttöliitymätiedoston lataamiseen


# KÄYTTÖLIITTYMÄN LUOMINEN
# ------------------------

# Luodaan käyttöliittymätiedoston lataajaobjekti QUiLoader-luokasta
loader = QUiLoader()

# Määritellään sovellus objekti
app = QtWidgets.QApplication(sys.argv)

# Luodaan pääikkunan objekti ui-tiedoston perusteella, pääikkunalla ei ole isäntäobjektia
window = loader.load('mainWindow.ui',None)

# Asetetaan pääikkunan nimi
window.setWindowTitle('TÄMÄ ON PÄÄIKKUNA')

# Luodaan osoitin (pointer), joka viittaa käyttöliittymän elementtiin label
label = window.findChild(QtWidgets.QLabel, 'label')

# Mutetaan label-elementin sisältöä
label.setText('Muutettu tekstiä')

# Luodaan osoitin sovelluksen tilariville
statusBar = window.findChild(QtWidgets.QStatusBar, 'statusbar')

# Kirjoitetaan teksti tilariville ja pidetään se näkyvissä koko ajan (-1)
statusBar.showMessage('Kaikki hyvin', -1)


# Määritellään ikkuna näkyväksi, oletuksena kaikki ikkunat ovat piilotettuja
window.show()

# Ajetaan sovellus, tämä luo tapahtumankäsittelijän (event loop)
# Python 2 sovelluksissa komento on app.exec_(), tuettu edelleen
app.exec()
```

> :warning: Jos VisualStudio Codessa on koodin analysointi käytössä, esim. tietotyyppitarkistusten takia, edellinen koodi merkitään virheelliseksi. Kun se on pois käytöstä, koodi toimii. Jos tarkistus halutaan pitää käytössä on tarkistettava, että osoitin palauttaa muun kuin tyhjän arvon. Seuraavassa koodikatkelmassa tarkistus on päällä. Asetus löytyy: `Extensions-Pylance-Manage-Python>Analysis: TypeCheckingMode`

```python
# Luodaan osoitin (pointer), joka viittaa käyttöliittymän elementtiin label
label = window.findChild(QtWidgets.QLabel, 'label')

# Tarkistetaan, että elementti on olemassa
if label != Nonne:
   

   # Mutetaan label-elementin sisältöä
   label.setText('Muutettu tekstiä')
```

## Python-tiedostoksi käänetty käyttöliitymä

Joskus on helpompaa käsitellä käyttöliittymäelementtejä suoraan Python-objektina. Käyttöliittymätiedoston konvertoidaan komenolla `pyside6-uic mainWindow.ui -o ui_MainWindow.py`. Konvertoidun tiedoston alku näyttää seuraavlata:

```python
```