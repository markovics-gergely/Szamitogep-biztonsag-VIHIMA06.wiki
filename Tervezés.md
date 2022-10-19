# Feladat 
Az első fázis során a tervezésen van a hangsúly. Ebben a részben a rendszer architektúraterveit kell elkészíteni. A beadáskor az SDL folyamat requirements és design fázisaihoz tartozó dokumentumokat, valamint egy tesztelési tervet kell leadni. Ezeket az anyagokat a projekt wiki oldalán kell elkészíteni. (A beadás a wiki git commit.)
# Követelményspecifikáció
A rendszerfejlesztés első fázisa a követelmények meghatározása, ahol megfogalmazzuk a rendszertől elvárt funkcionalitást klienns és szerveroldalon, valamint a biztonsági követelményeket.

## Funkcionális követelmények
### Felhasználókezelés
A rendszerben kétféle felhasználót különböztetünk meg. Az adminisztrátor felhasználó a többi felhasználóval szemben kiváltságokat élvez, mivel képes adatokat módosítani vagy törölni azokat.

A felhasználók regisztrálhatnak, majd a regisztrált felhasználók beléphetnek. A bejelentkezés segít az adminisztrátorok azonosításában.

### CAFF funkcionalitás
A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia és vele történő műveleteket.:

* feltölteni: A felhasználóknak tudni kell CAFF fájlt feltölteni, ami megjelenik az áruházban
* letölteni: A felhasználóknak tudni kell CAFF fájlt letölteni, amit az áruházban található elemek közül tehet meg
* keresni: A felhasználóknak tudni kell az áruház termékei között szűrni
* vásárolni: A felhasználóknak tudni kell az áruház termékei közül vásárolni, aminek hatására a kép megjelenik a saját "könyvtárában"

* (az adminisztrátor a korábbiakban említett módon tud adatok módosítani és törölni is)


![UML use-case diagram](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/usecase.PNG)


![Data Flow Model](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/DFM.PNG)


## Biztonság
### STRIDE és abuse case-ek

A veszélyforrások(threatek) meghatározásához a STRIDE keretrendszert használjuk, ami a következőket tartalmazza:
- Megszemélyesítés
- Hamisítás
- Tevékenységek letagadása
- Információszivárgás
- Szolgáltatás-megtagadás
- Jogosultsáagi szint emelése

**Lehetséges abuse-case-ek:**
- Egy felhasználó admnisztrátorként vagy másik felhasználóként próbál bejelentkezni.
- Egy felhasználó megpróbál hozzáférni másik felhasználó személyes adataihoz.

### Biztonsági követelmények és célok

A webáruházat felhasználók(vásárlók/eladók) és adminisztrátorok használják, tehát velük kerülhet interakcióba a rendszer. Mivel a viselkedésükre nincs befolyásunk, ezért a velük történő interakciókat kell bizalmi szempontból helyesen kezelni. A rendszer működéséhez a felhasználók adatainak tárolásán túl szükség lesz a feltöltött képek tárolásásra is, valamint a kapcsolatok létrehozására a feltöltött képek és az azokat feltöltő felhasználó, továbbá a felhasználók és az általuk vásárolt képek között.

A szoftver biztonsági követelményeit kategóriákba sorolhatjuk. A CIA-modell, amely a titkosságot, az integritást és a rendelkezésre állást jelenti, leírja azt a három fontos célt, amelyet a kiberbiztonság terén teljesíteni kell. Másrészt a hitelesítésre, engedélyezésre és elszámolásra utaló AAA modell azokat a módszereket írja le, amelyeken keresztül a kiberbiztonság három fontos célja elérhető.

* **C (confidentiality) :**	
    - A felhasználók adataihoz csak saját maguk és az adminisztrátorok férhetnek hozzá.
    - A felhasználók csak a saját megvásárolt képeiket láthatják és az eladó képeket.
    - Az adminisztrátorok minden felhasználó adataihoz és képeihez hozzáférhetnek.
* **I (integrity):**
    - A felhasználók csak az általuk feltöltött képek szerkesztésére/törlésére jogosultak,valamint csak a saját kommentjeiket szerkeszthetik.
-Az adminisztrátorok minden komment és kép szerkesztésére jogosultak.
* **A (availability):**
    - A felhasználók hozzáférhetnek saját adataikhoz és képeikhez mindig.
* **A (Authentication):**
    - A felhasználónak azonosítania kell magát jelszó ismeretével, hogy bejelentkezés után használhassa a rendszert.
    - Az adminisztrátornak azonosítania kell magát jelszó ismeretével.
* **A (Authorization):**
    - A felhasználónak megfelelő szintű hozzáféréssel kell rendelkeznie a hitelesítési adatai alapján. Ez a legkisebb jogosultság elvéhez kötődik, amely kimondja, hogy a felhasználóknak, eszközöknek, programoknak és folyamatoknak elegendő engedélyt kell adni a szükséges funkcióik elvégzéséhez, és egy cseppet sem kell többet, a webáruház esetében a felhasználók kizárólag saját képeik eladására, saját kommentjeik szerkesztésére és a megvásárolt képeik hozzáférésére jogosultak, valamint további képek megvásárlására.
    - Az adminisztrárorok teljes hozzáférésel rendelkeznek a rendszer felett.
* A (accounting):
  - A felhasználók tevékenységét naplózni kell.

A megvalósítandó biztonsági célok tehát a biztonságos adattárolás, a naplózós, a szerepkör alapú hozáférés-védelem,
valamint a felhasználói fiókok menedzsmentje.
# Architektúra tervek

Az alkalmazást kliens-szerver architektúra segítségével tervezzük megvalósítani. Az architektúrában a kliensoldali alkalmazásként az Angular webalkalmazás-keretrendszert tervezzük kialakítani. A szerveroldali REST API alkalmazást pedig egy ASP.NET Core keretrendszerű komponens fogja megvalósítani.

A felhasználó a kliens webalkalmazás segítségével jelentkezik be vagy regisztrál, ami HTTPS protokoll segítségével továbbítja a szervernek a szükséges információkat. Az autentikáció JSON web tokenek segítségével HTTP Bearer authentication használatával fog végbemenni.

| ![clientserver](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/clientserver.PNG) |
|:--:|
| *Kliens-szerver architektúra leegyszerűsítve* |

# Struktúra tervek

Az alkalmazás struktúráját elsősorban komponens diagramokon mutatjuk be, külön-külön a kliens és szerver működésére.

## Kliens struktúrája

A kliensoldali Angular alkalmazás elsősorban az MVC architektúra elveit követi. Fő feladata a felhasználóval való kommunikáció és a szükséges adatok továbbítása a szerver felé és lekérdezések eredményének prezentálása.

| ![client](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/client.PNG) |
|:--:|
| *Kliens példa komponens diagram* |

## Szerveroldali struktúra

A szerver feladata egy REST API réteg szolgáltatása a kliens felé, és a képállományok eltárolása és kiszolgálása a felhasználóknak.

A szervert egy háromrétegű ASP.NET Core alkalmazás valósítja meg egy hozzácsatolt sql adatbázis szerverrel. 

A legfelső API réteg feladata a külső kapcsolat biztosítása controllereken keresztül, emellett tesztelésre egy Swagger felület biztosítása. Emellett biztosítja a jogosultságok megfelelő használatát a kívülről kapott token olvasásával.

A középső üzleti logikai réteg feladata a mindenféle logikai funkciók és átalakítások implementálása, majd a megfelelő adatbáziskezelő komponens felé továbbítása. Emellett a natív parser komponens kezelése is rá van bízva.

Az architektúrában legalsó adatelérési réteg feladata az adatbázis tábláinak beállítása, és a megfelelő elérési pontok biztosítása a lekérdezéseknek.

| ![server](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/server.PNG) |
|:--:|
| *Szerver komponens diagram* |

Az alkalmazásban 4-féle repository található, ahogy az ábra mutatja:

- UserRepository:  
    Itt találhatóak az egyes regisztrált felhasználók és nekik az adataik. A megfelelő titkosítási beállításokat használva.
- CommentRepository:  
    Ebben az egyes Caff fájlokhoz tudnak a felhasználók hozzászólásokat létrehozni vagy lekérdezni. Az adminisztrátornak kialakítva egy módósítási és törlési funkció.
- LogRepository:  
    Az alkalmazás naplózása található meg benne a rendszereseményekről és naplóbejegyzésekről az adminisztrátor számára az auditálási követelmény alapján.
- CaffRepository:  
    Rendszer fő funkciójának táblái találhatóak itt, az egyes Caff képállományok eltárolása a felhasználók számára.

A logikai rétegben ezek a repository-k vannak meghívva, ahol a megvalósított funkcióknak szüksége van rájuk. A naplózási repository például több szolgáltatásban is használva van, hogy többféle tevékenységet is lehessen naplózni.

Az alkalmazás legvastagabb szolgáltatása a CaffService, ami egyszerre foglalkozik a CaffRepository felé irányítással, és a Parser alkalmazás segítségével a bonyolultabb konverziókkal is.

Az egyes funkciókhoz az alkalmazáson belüli jogosultságkezelés a UserService szolgáltatáson keresztül történik, ami lekérdezi az aktuális felhasználóhoz köthető információkat és jogokat, amiket fel lehet használni a lekérdezések kialakításában.

A támadási felület csökkentésére nem csak a szolgáltatáson keresztüli jogosultságkezelés ad lehetőséget, hanem az egyes API végpontok jwt alapú védelem alatt is állnak. Tehát a bejelentkezett felhasználó tokenjét eltárolja a kliens, és az alapján ad neki engedélyt az egyes végpontokra. Ezáltal el tudjuk határolni az olyan funkciókat amikhez nem szükséges belépni, mint a regisztráció vagy belépés, vagy az olyan funkciókat amik csak az adminnak vannak megengedve.

# Rendszer viselkedése

A rendszer viselkedését pár példa szekvencián keresztül mutatjuk be, ahol a főbb funkciók használata van bemutatva.

![login](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/login.PNG)

![register](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/register.PNG)

![upload](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/upload.PNG)

![download](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/download.PNG)

![purchasecaff](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/purchasecaff.PNG)

![writecomment](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/writecomment.PNG)

![viewlibrary](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/viewlibrary.PNG)

![viewstore](https://github.com/markovics-gergely/Szamitogep-biztonsag-VIHIMA06/blob/main/assets/viewstore.PNG)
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
