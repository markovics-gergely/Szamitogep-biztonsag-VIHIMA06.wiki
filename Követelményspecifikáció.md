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
