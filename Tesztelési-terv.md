# Tesztelési terv 
Annak érdekében, hogy meggyőződjünk az alkalmazás működésének helyességéről és biztonságosságáról, a fejlesztés minden fázisában különféle eszközöket alkalmazunk. Ezeket többféleképpen is lehet csoportosítani (pl. a tesztelt komponens mérete, módszertan, időrendiség). Mivel a feladat fel van osztva három részre, ezért célszerű ezt követni, és az időrendi csoportosítást alkalmazni. 
<p>
A fejlesztés során az alapvető clean code alapelveket fogjuk betartani (pl. változók elnevezése, függvények komplexitása). Ezen kívül a kód formázását az adott keretrendszerben lévő konvenciókhoz igazítjuk (pl. .NET-ben PascalCase a propertykre, interfészek I betűvel kezdődnek). Ezek betartását statikus kódellenőrző szoftverek segítségével ellenőrizhetjük, amikről a releváns szekcióknál lesz szó.

## Design és tervezés
Ebben a fázisban csak manuális tesztelési módszereket használunk. A design részben különösen nagy szerepet kap a validáció, tehát figyelnünk kell arra, hogy a specifikált rendszer teljesítse a feladat által támasztott elvárásokat. Amennyiben ez teljesül, akkor erre a részre vonatkozóan nincsen több tesztelési feladatunk, hiszen a feladatkiírás az egyetlen leírás a rendszerről, amivel össze kell vetni a design tervet. Ugyanezért viszont körültekintően kell megírni a rendszer követelményeit, hiszen a későbbi tesztelési folyamatok során ez lesz az a dokumentum, ami alapján verifikálni kell a rendszer működését. Ezért a követelmények összeírásakor észben kell tartani, hogy a megfogalmazott funkciók meglétét és helyes működését alá tudjuk-e támasztani tesztekkel.
<p>
Az architektúra tervezés részben a design dokumentumot használjuk mint referencia. Ellenőriznünk kell, hogy a tervezett rendszerben megjelennek-e mindazok a funkciók és biztonsági elvárások, amiket megfogalmaztunk az előző részben.

## C/C++ parser implementálása
Ebben a fázisban a rendszernek csak egy komponense áll rendelkezésünkre, ami egy jól megfogalmazott funkciót teljesít. Emiatt a parsert abból a szempontból kell tesztelnünk, hogy ezt az egy funkciót helyesen látja-e el. A következő tesztelési módszereket alkalmazzuk:
* Manuális statikus kódanalízissel ellenőrizzük, hogy a parsert a fájlspecifikációnak megfelelően implementáltuk-e
* Manuális dinamikus tesztelés. Ennek során a programnak kézzel adunk megfelelő és nem megfelelő bemeneteket, és ellenőrizzük a működés helyességét 
* [CPAchecker](https://cpachecker.sosy-lab.org/) és [Cppcheck](https://cppcheck.sourceforge.io/) segítségével automatikus statikus kódanalízist végzünk
* A rendszer robosztusságát fuzzinggal ellenőrizzük az [american fuzzy lop](https://lcamtuf.coredump.cx/afl/) eszközzel
* Mivel a memóriafoglalás manuális, ezért biztosnak kell lennünk benne, hogy a program memóriaszivárgás-mentes. Erre egy megfelelő eszköz a [Valgrind](https://valgrind.org/)

## A teljes rendszer implementálása
Ekkor már a teljes rendszer rendelkezésünkre áll, ezért most már az ezek közötti együttműködést is vizsgálhatjuk, illetve a tesztek során ellenőrizhetjük a design dokumentumban lévő követelmények teljesülését. Ennek érdekében ebben a fázisban az alábbi teszteket végezzük el:
* Unit tesztek az egyes modulok elkülönített teszteléséhez. Az egyes programozási nyelvekhez sok különféle könyvtár elérhető, pl. .NET esetén a tesztek írásához használhatunk [xUnit](https://xunit.net/)-ot, objektumok mockolásához [Moq](https://github.com/moq/moq4)-t, a kódlefedettség vizsgálatához pedig  [AltCover](https://github.com/SteveGilham/altcover)-t
* Integrációs tesztek az egyes komponensek együttműködésének vizsgálatához. .NET esetén a megírt logikát felhasználva hozhatunk létre egy tesztkörnyezetet a [Microsoft.AspNetCore.Mvc.Testing](https://www.nuget.org/packages/Microsoft.AspNetCore.Mvc.Testing) NuGet csomag segítségével. Az előző eszközökkel kombinálva felállíthatunk különböző tesztelési eseteket, amelyek során mi választhatjuk ki, hogy mely komponensek vegyenek abban részt.
* End-to-end tesztek az egész rendszer ellenőrzéséhez. Egy erre alkalmas eszköz például a [Cypress](https://www.cypress.io/). Ez már a rendszer egészét igénybe veszi, szimulálja az alkalmazás valós felhasználási eseteit.
* Manuális satikus kódellenőrzés saját magunk vagy valaki más által
* Automatikus statikus kódellenőrzés és sebezhetőség vizsgálat [SonarQube](https://www.sonarqube.org/) eszköz segítségével
* Amennyiben csak a szervert szeretnénk tesztelni, akkor mi állíthatunk össze és küldhetünk HTTP kéréseket [Swagger](https://swagger.io/) vagy [Postman](https://www.postman.com/) segítségével
* Weboldal penetrációs tesztelése [OWASP ZAP](https://www.zaproxy.org/) segítségével