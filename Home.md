## WIKI SCXML2VoiceXMLJ
Projekt do předmětu PB138: Aplikace pro převod konečného automatu popsaného pomoci SCXML na dialogovou strategii popsanou pomoci VoiceXML (SCXML2VoiceXMLJ)

#### Použití
Spustitelná třída je cz.muni.fi.pb138.scxml2voicexmlj.SCXML2VoiceXMLJ. Aplikace byla zamýšlena podobně jako unixová konzolová utilita. Typický příklad použití:

java SCXML2VoiceXMLJ -i vstupniSCXML.scxml -s vystupniSRGS.grxml -v vystupniVoiceXML.vxml

#### Vývojáři projektu:

**Petr Domkař**

[Závěrečná zpráva](http://wallecnik.github.io/SCXML2VoiceXMLJ/domkar.html)

* Vedoucí, organizace
* Testy, Příprava vstupních a testovacích dat

**Tomáš Válka**

[Závěrečná zpráva](http://wallecnik.github.io/SCXML2VoiceXMLJ/valka.html)

* organizace
* [CMD](https://github.com/pdomkar/SCXML2VoiceXMLJ/wiki/Command-line-component) (ošetření vstupu uživatele a korektnost vstupních souborů)
* Propojení jednotlivých komponent, jejich formát výstupních dat
* Konzultace vstupních a výstupních souborů a způsobu převodu mezi XML formáty

**Václav Hála**
[Závěrečná zpráva](http://wallecnik.github.io/SCXML2VoiceXMLJ/hala.html)
* [Komponenta](https://github.com/pdomkar/SCXML2VoiceXMLJ/wiki/VoiceXML-component) pro vytvoření souboru VoiceXML (s referencemi na gramatiky SRGS)

**Petr Mejzlík**

[Závěrečná zpráva](http://wallecnik.github.io/SCXML2VoiceXMLJ/mejzlik.html)

* [Komponenta](https://github.com/pdomkar/SCXML2VoiceXMLJ/wiki/SRGS-component) pro vyseparátování gramatik z SCXML a výstupu jednotlivých gramatik jako Mapa
