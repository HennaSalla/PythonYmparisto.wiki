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

Joskus on helpompaa käsitellä käyttöliittymäelementtejä suoraan Python-objektina. Käyttöliittymätiedoston konvertoidaan komenolla `pyside6-uic mainWindow.ui -o MainWindow.py`. Konvertoidun tiedoston alku näyttää seuraavlata:

```python
# Form generated from reading UI file 'mainWindow.ui'
# ===================================================

# Tarvittavat kirjastot, tulevat automaattisesti ei-käytetyt poistettu
from PySide6.QtCore import (QCoreApplication, QMetaObject, QRect)
from PySide6.QtWidgets import (QLabel, QLineEdit,
    QMenuBar, QPushButton, QStatusBar, QWidget)

# Luokka, josta luodaan varsinaisen ohjelman pääikkuna
class Ui_MainWindow(object):
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 1008)
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(10, 10, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(10, 40, 201, 16))
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(130, 10, 75, 23))
        MainWindow.setCentralWidget(self.centralwidget)
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)

        QMetaObject.connectSlotsByName(MainWindow)

    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
```

Koodissa määritellään elementtien tyypit ja nimet sekä niiden sijainti ja koko tulevassa ikkunaobjektissa. Esim. `self.pushButton.setGeometry(QRect(130, 10, 75, 23)))` määrittelee painiikkeen sijainim: vasemman yläkulman koordinaatit ikkunassa ovat x: 130 px Y: 10 px, leveys: 75 px ja korkeus: 23 px. Määritykset talentuvat luokkaan, jossa on metodi `setupUi`, joka mahdollistaa elementin käsittelyn. Varsinainen pääohjelma perii tämän luokan ja kutsuu `setupUi`-metodia.

Varsinaisessa pääohjelmassa luodaan ikkunaolio. Sen tekemisenn tehdään uusi luokka, joka perii sekä `QMainWindow` että edelisen koodin `Ui_MainWindow` luokat. Tämän luokan konstruktori kutsuu sitten `setupUi`-metodia. Pääohjelma luo sovelluksen `QApplication`-luokasta. Ikkunaa on muistettava tehdä näkyväksi, koska Qt:ssa ikkunat ovat oeltuksena piilotettuja (hidden). Koodi päättyy tapahtumankäsittelijän (event loop / event handler) käynnistämiseen.

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNETYSTÄ KÄYTTÖLITTYMÄTIEDOSTOSTA (MainWindow.py)
# ===================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Polkumääräykset
import sys # Käynistysargumentit

from PySide6 import QtWidgets #Qt-vimpaimet
from MainWindow import Ui_MainWindow # Käänetyn käyttöliitymän luokka

# Märitellään luokka, joka perii QMainWindow- ja UI_MainWindow luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""

    # Määritellään oliomuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.setupUi(self)

# Luodaan sovellus
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynistetään sovellus ja tapahtumienkäsittelijä
app.exec()   
```

Seuraavssa esimerkissä on kokonainen Pythoniksi käänetty käyttöliittymä, jossa on signal-slot-rakenne ja tyylimääritys sekä lisättyjä komentteja:

```python
# -*- coding: utf-8 -*-

################################################################################
## Form generated from reading UI file 'mainWindow.ui'
##
## Created by: Qt User Interface Compiler version 6.8.0
##
## WARNING! All changes made in this file will be lost when recompiling UI file!
################################################################################

from PySide6.QtCore import (QCoreApplication, QDate, QDateTime, QLocale,
    QMetaObject, QObject, QPoint, QRect,
    QSize, QTime, QUrl, Qt)
from PySide6.QtGui import (QBrush, QColor, QConicalGradient, QCursor,
    QFont, QFontDatabase, QGradient, QIcon,
    QImage, QKeySequence, QLinearGradient, QPainter,
    QPalette, QPixmap, QRadialGradient, QTransform)
from PySide6.QtWidgets import (QApplication, QLabel, QLineEdit, QMainWindow,
    QMenuBar, QPushButton, QSizePolicy, QStatusBar,
    QWidget)

class Ui_MainWindow(object): 

    # Luodaan pääikkuna
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 1008)

        # Määritellään päävimpain, jonka sisälle muut vimpaimet sijoitetaan
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")

        # Määritellään käyttöliittymäelementit päävimpaimen sisälle
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(10, 10, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(10, 60, 201, 16))
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(150, 10, 75, 23))
        self.tulostaPushButton = QPushButton(self.centralwidget)
        self.tulostaPushButton.setObjectName(u"tulostaPushButton")
        self.tulostaPushButton.setGeometry(QRect(260, 10, 75, 23))

        # Tehdään oletusfontista poikeava fonttiasetus
        font = QFont()
        font.setFamilies([u"MV Boli"])
        font.setPointSize(10)
        font.setBold(False)

        # Käytetään fonttiasetusta painikkeessa
        self.tulostaPushButton.setFont(font)

        # Määritellään painikkeen tyyliasetukset
        self.tulostaPushButton.setStyleSheet(u"background-color: rgb(218, 145, 109);")

        # Asetetaan pääikkuna päävimpain
        MainWindow.setCentralWidget(self.centralwidget)

        # Määritellään valikko- ja tilarivit
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")

        # Luodaan tyhjä valikkorivi
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)

        # Luodaan tilari
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        # Kutsutaan metodia, joka muodostaa 8 bittiset elementtien nimet
        self.retranslateUi(MainWindow)

        # Määritellään singnaali, joka annetaan kuin tekstikenttää "lineEdit" muokataan 
        self.lineEdit.textChanged.connect(self.label.setText)

        QMetaObject.connectSlotsByName(MainWindow)

    # Metodi elementtien nimien muutamiskeis Unicode -> 8 bit
    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
        self.tulostaPushButton.setText(QCoreApplication.translate("MainWindow", u"Tulosta", None))
```

### Koodin suojaaminen ylikirjoittamiselta

Kun käytetöön Python-koodiksi käänettyjä `ui`-tiedostoja vaarana on se, että oma koodi tulee ylikirjoitetuksi aina käyttölitymää päivitetäessä. VisualStudio Code-laajennus `Qt for Python` luo aina uuden python-käyttöliitymän, kun `.ui`-tiedostoa tallenetaan QtDesignerissa. Laajennus nimeää käänetyn tirdoston `_ui.py`-pääteellä. Tästä syystä oma koodi ja automaattisesti luotu koodi kanattaa eriyttää. Seuraavssa esimerkissä näin on tehty määritelemällä pääikkunan luokalle ominaisuus `ui`, jonka sisällä on käännetyn käyttöliitymän elementit ja valmiit toiminnot:

```python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNETYSTÄ KÄYTTÖLITTYMÄTIEDOSTOSTA (mainWindow_ui.py)
# ===================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Polkumääräykset
import sys # Käynistysargumentit

from PySide6 import QtWidgets #Qt-vimpaimet
from mainWindow_ui import Ui_MainWindow # Käänetyn käyttöliitymän luokka

# Märitellään luokka, joka perii QMainWindow- ja UI_MainWindow luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""

    # Määritellään oliomuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Luodaan käyttöliitymä konvertoidun tiedoston perusteella MainWindown ui-ominaisuudeksi. Tämä suojaa lopun MainWindow-olion ylikirjoitukselta
        self.ui = Ui_MainWindow()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.ui.setupUi(self)

        # OHJELMOIDUT SINGAALIT
        # ---------------------

        # Kun Tulosta painiketta on klikattu, kutsutaan updatePrintedLabel-metodia
        self.ui.tulostaPushButton.clicked.connect(self.updatePrintedLabel)

    # OHJELMOIDUT SLOTIT
    # ------------------

    # Muutetaan tulostettuLabel:n sisältö: teksti ja väri
    def updatePrintedLabel(self):
        self.ui.tulostettuLabel.setText('Tulostettu')
        self.ui.tulostettuLabel.setStyleSheet(u"color: rgb(0, 255, 0);")

# Luodaan sovellus
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynistetään sovellus ja tapahtumienkäsittelijä
app.exec()
```

