# Vítejte na UčímeSeDoMaŠkola wiki!
Ano, učíme se doma, ale také do maškola ;)

## Popis
Tento addon přidá na stránku s domácími úkoly (http://www.maskola.cz/cz-informace-pro-tridy) možnost zvýraznit si oblíbené třídy a označování hotových domácích úkolů s jejich barevným zvýrazněním.
Addon nemá žádné nastavení.
Addon neodesílá žádná data o splněných úkolech ani učitelům, ani nikam jinam. Označené třídy/úkoly jsou uloženy v lokálním úložišti pro použití při dalaší návštěvě webové stránky.

## Proč rozšíření
V roce 2020 nás od 11. března do ??? školy zasáhlo mimořádné opatření viz. [[1]](http://mzcr.cz/dokumenty/mimoradna-opatreni-ministerstva-zdravotnictvi-zakazuji-konani-hromadnych-akci-na_18698_1.html) [[2]](http://mzcr.cz/Soubor.ashx?souborID=40549&typ=application/pdf&nazev=Mimo%C5%99%C3%A1dn%C3%A9%20opat%C5%99en%C3%AD%20-%20uzav%C5%99en%C3%AD%20z%C3%A1kladn%C3%ADch,%20st%C5%99edn%C3%ADch%20a%20vysok%C3%BDch%20%C5%A1kol%20od%2011.%203.%202020.pdf), tj. byly zavřené školy, a tak se výuka přesunula ze škol do domácností. 

Naše Masarykova základní škola a Mateřská škola Brno [maskola.cz](http://www.maskola.cz/) začala intenzivně používat metody výuky na dálku různými kanály, jako jsou hromadný email, youtube.com, telekonference.cz, zoom.com.
Zejména však prostřednictvím vlastních webových stránek, kde pedagogický sbor průběžně zveřejňoval informace pro žáky a rodiče pro jednotlivé třídy.

Jak čas běžel, informací a úklů přibývalo, někdy ráno, někdy večer, jindy nahodile, až jsem se v tom začal ztrácet. Doma se válely vytištěné listy s vybranými úkoly, ve kterých jsme si splněné úkoly odškrtávali. Pak nastalo martýrium, jak zjistit na webu co už máme hotovo, co zbývá a hlavně co jsou nové úkoly. Navíc děti jsou každé v jiné třídě i na různém stupni. Znamená to spoustu klikání a hledání..

A v tom mě to napadlo: udělám si rozšíření do webového prohlížeče, které <strike>mi to usnadní</strike> usnadní nejenom mně. V úterý 14.4.2020 byl uveřejněn odkaz na toto rozšíření v aktualitách na hlavní stránce [maskola.cz](http://www.maskola.cz/). 
Všechno je jednou poprvé.



## Co to umí
Rozšíření vylepší webovou stránku [Informace pro třídy](http://www.maskola.cz/cz-informace-pro-tridy) následujícím způsobem:

* Třídy:
  * zobrazí oba stupně tříd v jdenom sloupci
  * třídy lze nastavit jako oblíbené se zvýrazněním
  * lze skrýt všechny ostatní třídy, které nejsou označey jako oblíbené
* Úkoly:
  * do nadpisu úkolu jsou vloženy ikony pro práci s úkloy
  * označit jako hotové - úkol je podbarven zeleně a tělo úkolu je skryto, tj. zůstane vidět jen nadpis
  * zvýraznit důležitý úkol - nadpis úkolu je podbarven
  * trvale smazat úkol - úkol je odstraněn ze seznamu úkolu
  * skrývat úkoly nezávisle na označení hotové (od verze 2.3)
* Toolbar:
  * UcimeSeDoMaSkola toolbar s ikonami se zobrazí nad seznamem tříd
  * ikona "Skrýt všechny neoznačené třídy" skryje/zobrazí neoznačené třídy
  * ikona "Obnovit všechny trvale smazat úkoly" obnoví smazané úkoly ve všech třídách
  * ikona "Resetovat třídy a úkoly do výchozího nastavení" smaže veškerá data v souvislosti s tímto rozšíření, tzv. reset

![UcimeSeDoMaSkola.gif](https://raw.githubusercontent.com/jpachta/UcimeSeDoMaSkola/master/media/images/UcimeSeDoMaSkola.gif)

Rozšíření zobrazí vlastní ikonku v panelu webového prohlížeče. Po kliknutí na ikonu se zobrazí menu s možnostmi otevření webové stránky školy / stránky s informacemi pro třídy / domovskou stránku na github.com.
Pokud Vám není ikonka na toolbaru vhod, lze ji jednoduše skrýt: pravým kliknutím na ikonu zvolte "Odstranit z toolbaru" (Remove from toolbar).

![UcimeSeDoMaSkola.png](https://raw.githubusercontent.com/jpachta/UcimeSeDoMaSkola/master/media/images/UcimeSeDoMaSkola_popup.png)


## Instalace
Jednoduchý návod pro snadnou instalaci bez hledání:

* Chrome
  * Instalace:
    * Addon je k dispozici v [Chrome web store](https://chrome.google.com/webstore/detail/ucime-se-do-maskola/fnlmjkcmkpagckpcdnhbpnkblfknimhk)
  * Odinstalace:
    * Menu (...) > More tools > Extensions
    * UcimeSeDoMaSkola
    * [Remove]


* Opera
  * Instalace:
    * Opera umí používat add-ony Chromu pomocí rozšíření "Install Chrome Extensions"
    * Nejprve nainstalujte rozšíření: [Install Chrome Extensions](https://addons.opera.com/cs/extensions/details/install-chrome-extensions/)
    * Poté nainstalujte rozšíření [UcimeSeDoMaSkola](https://chrome.google.com/webstore/detail/ucime-se-do-maskola/fnlmjkcmkpagckpcdnhbpnkblfknimhk)
    * Dokončete instalaci v přehledu rozšíření tlačítkem [Install] Menu > Extensions > Extensions Ctrl+Shift+E
  * Odinstalace:
    * Ctrl+Shift+E  nebo Menu > Extensions > Extensions
    * UcimeSeDoMaSkola
    * Klikněte na křížek v pravém horním rohu rámečku rozšíření [x]



* Firefox 
  * Tento addon se nepodařilo zalistovat do seznamu oficiálních Firefox Add-ons z důvodu omezeného dosahu tohoto rozšíření  "Due to the limited/non-public audience of this add-on". Proto byl zvolen druhý zůsob "self-distribution", kdy je rozšíření certifikováno a šířeno vlastními silami a instalace probíhá "ručně". Aktualizace jsou již prováděny plně automaticky.
  * Instalace:
    1. Instalace se spustí kliknutím na soubor [UcimeSeDoMaSkola.xpi](https://github.com/jpachta/UcimeSeDoMaSkola/raw/master/bin/2.x/ucimesedomaskola-2.3-fx.xpi)
    2. Firefox spustí instalační proces
    3. Pokud se instalační proces nespustí, tak lze soubor uložit na disk a poté jej přetáhnout na okno Firefoxu.
  * Odinstalace:
    1. otevřete Správce rozšíření (Add-ons Manager)
    2. klikněte na Rozšíření (Extensions)
    3. klikněte na menu "..." tři tečky
    4. zvolte "Odstranit" (Remove)
    5. potvrďte "Odstranit" (Remove)

## Oprávnění a práce s daty
Rozšíření pracuje pouze s webovou stránkou s domácími úkoly (http://www.maskola.cz/cz-informace-pro-tridy) 
Rozšíření nemá žádné uživatelské nastavení.
Rozšíření neodesílá žádná data o splněných úkolech ani učitelům, ani nikam jinam. 
Veškerá konfigurace je uložena v lokálním úložišti webového prohlížeče pro použití při dalaší návštěvě webové stránky.

## Název a ikona
Názvem rozšíření je slovní hříčka s odkazem na domácí samostudium a zkrácený název školy.
Ikona je pozměněné logo školy z maskola.cz doplněné o zelenou štříšku symbolizující domov i školu zároveň.
Logo školy je použito s laskavým svolením pana ředitele školy.


